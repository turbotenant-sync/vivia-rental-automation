import { z } from 'zod';
import { createEndpoint, WebhookEvents, Employees } from 'zite-integrations-backend-sdk';
import { Client } from '@hubspot/api-client';

export default createEndpoint({
  description: 'Single webhook intake for Stripe, HubSpot, QuickBooks, and external service events. Normalizes, deduplicates, routes, and logs every delivery.',
  webhook: {},
  inputSchema: z.object({
    // Flexible schema — every provider sends different shapes.
    // Common fields across providers:
    id: z.string().optional(),
    type: z.string().optional(),
    // Stripe shape
    data: z.object({
      object: z.record(z.unknown()).optional(),
    }).optional(),
    // HubSpot shape
    portalId: z.number().optional(),
    objectId: z.number().optional(),
    propertyName: z.string().optional(),
    propertyValue: z.string().optional(),
    subscriptionType: z.string().optional(),
    // QuickBooks shape
    entity: z.string().optional(),
    entityId: z.string().optional(),
    operation: z.string().optional(),
    // Generic fallback — capture everything else
    source: z.string().optional(),
    event: z.string().optional(),
    payload: z.record(z.unknown()).optional(),
  }).passthrough(),
  outputSchema: z.object({
    status: z.string(),
    eventId: z.string().optional(),
    result: z.string(),
  }),
  execute: async ({ input }) => {
    // ── 1. Detect source ──
    const source = detectSource(input);

    // ── 2. Derive a stable event ID for deduplication ──
    const rawEventId = input.id
      || (input.objectId ? `hs-${input.objectId}-${input.subscriptionType}` : undefined)
      || (input.entityId ? `qb-${input.entityId}-${input.operation}` : undefined)
      || `unknown-${Date.now()}`;

    const eventType = input.type
      || input.subscriptionType
      || (input.entity ? `${input.entity}.${input.operation}` : undefined)
      || input.event
      || 'unknown';

    // ── 3. Deduplication check ──
    const existing = await WebhookEvents.findOne({
      filters: { eventId: rawEventId },
    });
    if (existing) {
      return { status: 'duplicate', eventId: rawEventId, result: 'Event already processed — skipped' };
    }

    // ── 4. Log the event immediately (status = Processed; update to Failed on error) ──
    const logRecord = await WebhookEvents.create({
      record: {
        eventId: rawEventId,
        source,
        eventType,
        status: 'Processed',
        payload: JSON.stringify(input).slice(0, 10000),
      },
    });

    // ── 5. Route to handler ──
    try {
      switch (source) {
        case 'Stripe':
          await handleStripe(input, eventType);
          break;
        case 'HubSpot':
          await handleHubSpot(input);
          break;
        case 'QuickBooks':
          // Log only — no QuickBooks SDK connected
          console.log(`QuickBooks event: ${eventType}`, input.entityId);
          break;
        default:
          console.log(`Unrecognised source, logged for audit`, rawEventId);
      }
    } catch (err: unknown) {
      const message = err instanceof Error ? err.message : 'Unknown error';
      await WebhookEvents.update({
        id: logRecord.id,
        record: { status: 'Failed', errorMessage: message.slice(0, 250) },
      });
      return { status: 'error', eventId: rawEventId, result: message };
    }

    return { status: 'received', eventId: rawEventId, result: 'success' };
  },
});

// ── Source detection ──
function detectSource(input: Record<string, unknown>): string {
  if (typeof input.type === 'string' && (input.type.includes('payment_intent') || input.type.includes('charge') || input.type.includes('invoice') || input.type.includes('customer') || input.type.includes('checkout'))) return 'Stripe';
  if (input.portalId || input.subscriptionType) return 'HubSpot';
  if (input.entity || (typeof input.source === 'string' && input.source === 'quickbooks')) return 'QuickBooks';
  if (typeof input.source === 'string') return input.source;
  return 'Unknown';
}

// ── Stripe handler ──
async function handleStripe(input: Record<string, unknown>, eventType: string) {
  const dataObj = (input.data as Record<string, unknown>)?.object as Record<string, unknown> | undefined;
  if (!dataObj) return;

  if (eventType === 'payment_intent.succeeded') {
    const email = dataObj.receipt_email as string | undefined;
    if (email) {
      // Update matching employee's payroll status
      const emp = await Employees.findOne({ filters: { email } });
      if (emp) {
        await Employees.update({ id: emp.id, record: { payrollStatus: 'Active' } });
      }
    }
    console.log('Stripe payment succeeded:', dataObj.id, 'amount:', dataObj.amount);
  }

  if (eventType === 'payment_intent.payment_failed') {
    console.log('Stripe payment failed:', dataObj.id);
  }

  if (eventType === 'customer.created') {
    console.log('Stripe customer created:', dataObj.id);
  }
}

// ── HubSpot handler ──
async function handleHubSpot(input: Record<string, unknown>) {
  const subType = input.subscriptionType as string | undefined;
  const objectId = input.objectId as number | undefined;

  if (subType === 'contact.propertyChange' && objectId) {
    // Sync HubSpot contact changes back to employee record
    const hubspot = new Client({ accessToken: process.env.ZITE_HUBSPOT_ACCESS_TOKEN });
    try {
      const contact = await hubspot.crm.contacts.basicApi.getById(String(objectId), ['firstname', 'lastname', 'email', 'phone', 'lifecyclestage']);
      const props = contact.properties;

      const emp = await Employees.findOne({ filters: { hubSpotContactId: String(objectId) } });
      if (emp) {
        await Employees.update({
          id: emp.id,
          record: {
            firstName: props.firstname || undefined,
            lastName: props.lastname || undefined,
            phone: props.phone || undefined,
          },
        });
      }
    } catch {
      console.log('HubSpot contact sync skipped for objectId:', objectId);
    }
  }

  if (subType === 'deal.propertyChange') {
    console.log('HubSpot deal updated:', objectId);
  }
}
