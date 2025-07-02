This document provides a detailed, type-safe FSM specification for the Mostro protocol order lifecycle, designed for both human understanding and programmatic code generation. It includes all states, actions, transitions, type definitions, and implementation considerations.

## Type Definitions (TypeScript)

```typescript
type OrderID = string;
type UserID = string;
type Timestamp = number;
type Amount = number;
type Currency = 'BTC' | 'USD' | 'VES' | 'EUR' | 'ARS';

interface Order {
  id: OrderID;
  state: OrderState;
  kind: 'buy' | 'sell';
  amount: Amount;
  fiat_amount: Amount;
  fiat_code: string;
  payment_method: string;
  premium: number;
  created_at: Timestamp;
  updated_at: Timestamp;
  expires_at?: Timestamp;
  buyer_pubkey?: string;
  seller_pubkey?: string;
  hold_invoice?: string;
  buyer_invoice?: string;
  retry_count?: number;
  last_error?: string;
  buyer_dispute?: boolean;
  seller_dispute?: boolean;
  buyer_token?: number;
  seller_token?: number;
}

type OrderState =
  | 'pending'                // Initial state after order creation
  | 'active'                 // Order is active and being processed
  | 'canceled'               // Order was canceled by user
  | 'canceled-by-admin'      // Order was canceled by an admin
  | 'settled-by-admin'       // Order was settled by admin intervention
  | 'completed-by-admin'     // Order was completed by admin intervention
  | 'dispute'                // Order is in dispute
  | 'expired'                // Order has expired
  | 'fiat-sent'              // Fiat payment has been sent
  | 'settled-hold-invoice'   // Hold invoice has been settled
  | 'success'                // Order completed successfully
  | 'waiting-buyer-invoice'  // Waiting for buyer's invoice
  | 'waiting-payment'        // Waiting for payment
  | 'cooperatively-canceled' // Order was canceled by mutual agreement
  | 'in-progress';           // Order is in progress (dispute resolution)

type Action =
  // Order creation and taking
  | { type: 'new_order'; payload: Omit<Order, 'id' | 'state' | 'created_at' | 'updated_at'> }
  | { 
      type: 'take_sell'; 
      payload: { 
        order_id: OrderID; 
        buyer_pubkey: string; 
        invoice?: string;
      } 
    }
  | { 
      type: 'take_buy'; 
      payload: { 
        order_id: OrderID; 
        seller_pubkey: string;
      } 
    }
  
  // Payment flow actions
  | { 
      type: 'seller_paid'; 
      payload: { 
        order_id: OrderID; 
        hold_invoice: string;
      } 
    }
  | { 
      type: 'buyer_provides_invoice'; 
      payload: { 
        order_id: OrderID; 
        invoice: string;
      } 
    }
  | { 
      type: 'buyer_marks_fiat_sent'; 
      payload: { 
        order_id: OrderID;
      } 
    }
  | { 
      type: 'seller_releases'; 
      payload: { 
        order_id: OrderID;
      } 
    }
  | { 
      type: 'payment_succeeds'; 
      payload: { 
        order_id: OrderID; 
        txid: string;
      } 
    }
  | { 
      type: 'payment_failed'; 
      payload: { 
        order_id: OrderID; 
        error: string;
        retry_after?: Timestamp;
      } 
    }
  
  // Cancellation actions
  | { 
      type: 'cancel'; 
      payload: { 
        order_id: OrderID; 
        user_id: UserID;
      } 
    }
  | { 
      type: 'admin_cancel'; 
      payload: { 
        order_id: OrderID; 
        admin_id: UserID;
        reason?: string;
      } 
    }
  | { 
      type: 'coop_cancel'; 
      payload: { 
        order_id: OrderID; 
        user_id: UserID;
        counterpart_approval: boolean;
      } 
    }
  
  // Dispute actions
  | { 
      type: 'dispute'; 
      payload: { 
        order_id: OrderID; 
        user_id: UserID;
        is_buyer: boolean;
        reason: string;
        evidence?: string[];
      } 
    }
  | { 
      type: 'admin_take_dispute'; 
      payload: { 
        order_id: OrderID; 
        admin_id: UserID;
      } 
    }
  | { 
      type: 'admin_settle'; 
      payload: { 
        order_id: OrderID; 
        admin_id: UserID;
        resolution: 'buyer' | 'seller' | 'split';
        amount?: number;
        reason: string;
      } 
    }
  | { 
      type: 'admin_complete'; 
      payload: { 
        order_id: OrderID; 
        admin_id: UserID;
        resolution: string;
      } 
    };

interface Transition {
  from: OrderState | OrderState[];
  event: string;
  to: OrderState;
  guard?: (order: Order, action: Action) => boolean;
  action?: (order: Order, action: Action) => Promise<Partial<Order>>;
}
```

## Implementation Considerations

1. **Thread Safety**: Ensure all state transitions are atomic operations
2. **Persistence**: Save order state after each transition
3. **Idempotency**: Handle duplicate events gracefully
4. **Validation**: Validate all state transitions against the defined rules
5. **Event Sourcing**: Consider implementing event sourcing for auditability
6. **Retry Logic**: Implement exponential backoff for payment retries
7. **Timeouts**: Add timeouts for states where user action is expected

## State Machine Definition

### State Glossary

| State | Description |
|--------|-------------|
| `pending` | Initial state after order creation, waiting for a taker |
| `waiting_payment` | Order taken, waiting for seller to pay the hold invoice |
| `waiting_buyer_invoice` | Seller has paid, waiting for buyer's invoice |
| `active` | Order is active, waiting for fiat transfer |
| `waiting_release` | Fiat marked as sent, waiting for seller release |
| `settled_hold_invoice` | Seller released, processing payment to buyer |
| `payment_failed` | Payment to buyer failed, will retry |
| `success` | Order completed successfully |
| `canceled` | Order canceled by user or admin |
| `cooperatively_canceled` | Order canceled by mutual agreement |
| `seller_refunded` | Order canceled and seller refunded by admin |
| `dispute` | Order in dispute resolution |
| `settled_by_admin` | Dispute resolved by admin |

### Naming Conventions
- **States**: Use `snake_case` (e.g., `waiting_payment`)
- **Events**: Use present tense, descriptive names (e.g., `buyer_marks_fiat_sent`)
- **Actions**: Use imperative verbs (e.g., `createOrder`, `processPayment`)
- **Transitions**: Name them as `[current_state]_to_[next_state]` for clarity

### Error Handling
Each state transition should handle these error cases:
1. Invalid current state for the action
2. Missing required data for the transition
3. Permission/authorization failures
4. External service failures (e.g., payment processor)

### Timeouts
| State | Timeout | Action |
|-------|---------|--------|
| waiting_payment | 15 min | Auto-cancel |
| waiting_buyer_invoice | 1 hour | Remind buyer |
| active | 24 hours | Remind buyer |
| waiting_release | 48 hours | Notify admin |
| dispute | 7 days | Escalate |

---

## FSM State Transition Table (Granular)

### Standard Order Flow
| Current State | Action/Event | Next State | Notes |
|---------------|--------------|------------|-------|
| (none) | new_order | pending | Order is created and published |
| pending | take_sell (LN address, fixed amount) | waiting_payment | Seller must pay hold invoice |
| pending | take_sell (range/zero-amount) | waiting_buyer_invoice | Buyer must provide invoice |
| pending | take_buy | waiting_payment | Seller must pay hold invoice |
| waiting_payment | seller_paid | waiting_buyer_invoice | Invoice paid, waiting for buyer |
| waiting_buyer_invoice | buyer_provides_invoice | active | Order active, waiting fiat |
| active | buyer_marks_fiat_sent | waiting_release | Fiat sent, waiting release |
| waiting_release | seller_releases | settled_hold_invoice | Processing payment to buyer |
| settled_hold_invoice | payment_succeeds | success | Order completed |

### Payment Retry Flow
| Current State | Action/Event | Next State | Notes |
|---------------|--------------|------------|-------|
| settled_hold_invoice | payment_failed | payment_failed | Payment failed, will retry |
| payment_failed | retry_payment | settled_hold_invoice | Retrying payment |
| payment_failed | max_retries_exceeded | payment_failed | Manual intervention required |

### Cancellation Flows
| Current State | Action/Event | Actor | Next State | Notes |
|---------------|--------------|-------|------------|-------|
| `pending` | `cancel` | Creator | `canceled` | Order creator cancels |
| `waiting-payment` | `cancel` | Buyer | `canceled` | Buyer cancels before payment |
| `waiting-buyer-invoice` | `cancel` | Seller | `canceled` | Seller cancels before invoice |
| `active` | `cancel` | Buyer | `canceled` | Buyer cancels after payment |
| `active` | `admin_cancel` | Admin | `seller_refunded` | Admin cancels order |
| `active` | `coop_cancel` | Either | `cooperatively_canceled` | Both parties agree to cancel |
| `waiting_release` | `cancel` | Buyer | `canceled` | Buyer cancels after fiat sent |
| `waiting_release` | `admin_cancel` | Admin | `seller_refunded` | Admin cancels order |
| `waiting_release` | `coop_cancel` | Either | `cooperatively_canceled` | Both parties agree to cancel |
| `settled_hold_invoice` | `cancel` | Buyer | `canceled` | Buyer cancels after payment |
| `settled_hold_invoice` | `admin_cancel` | Admin | `seller_refunded` | Admin cancels order |
| `settled_hold_invoice` | `coop_cancel` | Either | `cooperatively_canceled` | Both parties agree to cancel |

### Dispute Resolution
| Current State | Action/Event | Next State | Notes |
|---------------|--------------|------------|-------|
| `active` | `dispute` | `dispute` | Dispute initiated |
| `waiting_release` | `dispute` | `dispute` | Dispute initiated |
| `settled_hold_invoice` | `dispute` | `dispute` | Dispute initiated |
| `dispute` | `admin_settle` | `settled_by_admin` | Admin resolves dispute |
| `dispute` | `admin_cancel` | `seller_refunded` | Admin cancels order |

### Dispute Initiation
| Current State | Action/Event | Actor | Next State | Notes |
|---------------|--------------|-------|------------|-------|
| `active` | `dispute` | Buyer | `dispute` | Buyer initiates dispute |
| `active` | `dispute` | Seller | `dispute` | Seller initiates dispute |
| `fiat-sent` | `dispute` | Buyer | `dispute` | Buyer disputes after fiat sent |
| `fiat-sent` | `dispute` | Seller | `dispute` | Seller disputes after fiat sent |

### Token Generation (On Dispute Initiation)
- Unique security tokens are generated for both parties
- Token assignment depends on who initiated the dispute:
  - Buyer-initiated: Buyer gets token A, Seller gets token B
  - Seller-initiated: Seller gets token A, Buyer gets token B
- These tokens are used for authentication in dispute resolution

### Dispute Resolution by Admin
| Current State | Action/Event | Actor | Next State | Notes |
|---------------|--------------|-------|------------|-------|
| `dispute` | `admin_take_dispute` | Admin | `in-progress` | Admin takes over dispute |
| `in-progress` | `admin_settle` | Admin | `settled-by-admin` | Admin resolves dispute |
| `in-progress` | `admin_complete` | Admin | `completed-by-admin` | Admin completes order |
| `in-progress` | `admin_cancel` | Admin | `canceled-by-admin` | Admin cancels order |

### Role-Specific Notes
- **Buyer-Initiated Disputes**:
  - Typically involve non-receipt of sats
  - May require additional verification of payment
  - May have different evidence requirements

- **Seller-Initiated Disputes**:
  - Typically involve non-payment or payment disputes
  - May require proof of fiat transfer
  - May have different timeouts for resolution

- **Admin Actions**:
  - Must validate security tokens for all dispute actions
  - Can override any dispute resolution
  - Must provide justification for all decisions
  - Actions are logged with admin signature

| Current State                | Action/Event                               | Next State                    | Notes/Description                                                     |
|------------------------------|--------------------------------------------|-------------------------------|-----------------------------------------------------------------------|
| (none)                       | new_order                                  | pending                       | Order is created and published                                        |
| pending                      | take_sell (LN address, fixed amount)       | waiting_payment               | Seller must pay hold invoice (LN address or fixed amount order)       |
| pending                      | take_sell (range/zero-amount)              | waiting_buyer_invoice         | Buyer must provide invoice (range or zero-amount order)               |
| pending                      | take_buy                                   | waiting_payment               | Seller must pay hold invoice (buy order taken by seller)              |
| waiting_payment              | seller_paid                                | waiting_buyer_invoice         | Seller paid hold invoice, waiting for buyer invoice                   |
| waiting_buyer_invoice        | buyer_provides_invoice                     | active                        | Buyer provides invoice, order is now active (fiat transfer phase)     |
| active                       | buyer_marks_fiat_sent                      | waiting_release               | Buyer marks fiat as sent                                              |
| waiting_release              | seller_releases                            | settled_hold_invoice          | Seller releases, Mostro pays buyer's invoice                          |
| settled_hold_invoice         | payment_succeeds                           | success                       | Buyer receives sats, order completed                                  |
| settled_hold_invoice         | payment_failed                              | payment_failed                | Payment to buyer failed; Mostro will retry; not a terminal state      |
| payment_failed               | retry_payment                               | settled_hold_invoice          | Mostro retries payment; may loop                                      |
| active                       | cancel / admin_cancel / coop_cancel         | canceled / seller_refunded / cooperatively_canceled | Order canceled by user, admin, or both parties |
| waiting_release              | cancel / admin_cancel / coop_cancel         | canceled / seller_refunded / cooperatively_canceled | Order canceled by user, admin, or both parties |
| settled_hold_invoice         | cancel / admin_cancel / coop_cancel         | canceled / seller_refunded / cooperatively_canceled | Order canceled by user, admin, or both parties |
| (any post-active)            | dispute                                    | dispute                       | Dispute initiated from any post-active state                         |
| dispute                      | admin_settle                               | settled_by_admin              | Admin settles dispute in favor of a party                             |
| dispute                      | admin_cancel                               | seller_refunded               | Admin refunds seller                                                  |
| settled_by_admin             | (final)                                    | (final)                       | Order settled by admin                                                |
| seller_refunded              | (final)                                    | (final)                       | Seller refunded by admin                                              |

---

## State Machine Implementation

### State Transition Table (Machine-Readable)

```typescript
const transitions: Transition[] = [
  // Standard Order Flow
  { from: 'pending', event: 'take_sell', to: 'waiting_payment', guard: isFixedAmount },
  { from: 'pending', event: 'take_sell', to: 'waiting_buyer_invoice', guard: isRangeOrZeroAmount },
  { from: 'pending', event: 'take_buy', to: 'waiting_payment' },
  { from: 'waiting_payment', event: 'seller_paid', to: 'waiting_buyer_invoice' },
  { from: 'waiting_buyer_invoice', event: 'buyer_provides_invoice', to: 'active' },
  { from: 'active', event: 'buyer_marks_fiat_sent', to: 'waiting_release' },
  { from: 'waiting_release', event: 'seller_releases', to: 'settled_hold_invoice' },
  { from: 'settled_hold_invoice', event: 'payment_succeeds', to: 'success' },
  
  // Payment Retry Flow
  { from: 'settled_hold_invoice', event: 'payment_failed', to: 'payment_failed', action: handlePaymentFailure },
  { from: 'payment_failed', event: 'retry_payment', to: 'settled_hold_invoice', guard: hasRetriesLeft },
  
  // Cancellations
  { from: ['active', 'waiting_release', 'settled_hold_invoice'], event: 'cancel', to: 'canceled', guard: isBuyer },
  { from: ['active', 'waiting_release', 'settled_hold_invoice'], event: 'admin_cancel', to: 'seller_refunded' },
  { from: ['active', 'waiting_release', 'settled_hold_invoice'], event: 'coop_cancel', to: 'cooperatively_canceled' },
  
  // Disputes
  { from: ['active', 'waiting_release', 'settled_hold_invoice'], event: 'dispute', to: 'dispute' },
  { from: 'dispute', event: 'admin_settle', to: 'settled_by_admin' },
  { from: 'dispute', event: 'admin_cancel', to: 'seller_refunded' }
];

// Example guard function
function isFixedAmount(order: Order, action: Action): boolean {
  return order.kind === 'sell' && order.amount > 0;
}

// Example action handler
async function handlePaymentFailure(order: Order, action: Action): Promise<Partial<Order>> {
  const retryCount = (order.retry_count || 0) + 1;
  return {
    retry_count: retryCount,
    last_error: action.payload?.error,
    updated_at: Date.now()
  };
}
```

### Mermaid State Diagram

```mermaid
stateDiagram-v2
    [*] --> pending: new_order
    
    %% Standard Order Flow
    state "Standard Flow" as sf {
        pending --> waiting_payment: take_sell (LN/fixed)
        pending --> waiting_buyer_invoice: take_sell (range/zero-amt)
        pending --> waiting_payment: take_buy
        waiting_payment --> waiting_buyer_invoice: seller_paid
        waiting_buyer_invoice --> active: buyer_provides_invoice
        active --> waiting_release: buyer_marks_fiat_sent
        waiting_release --> settled_hold_invoice: seller_releases
        settled_hold_invoice --> success: payment_succeeds
    }
    
    %% Payment Retry Flow
    state "Payment Retry" as pr {
        settled_hold_invoice --> payment_failed: payment_failed
        payment_failed --> settled_hold_invoice: retry_payment
        payment_failed --> payment_failed: max_retries_exceeded
    }
    
    %% Cancellation Flows
    state "Cancellations" as canc {
        state active_cancellations {
            active --> canceled: cancel
            active --> seller_refunded: admin_cancel
            active --> cooperatively_canceled: coop_cancel
        }
        state waiting_release_cancellations {
            waiting_release --> canceled: cancel
            waiting_release --> seller_refunded: admin_cancel
            waiting_release --> cooperatively_canceled: coop_cancel
        }
        state settled_cancellations {
            settled_hold_invoice --> canceled: cancel
            settled_hold_invoice --> seller_refunded: admin_cancel
            settled_hold_invoice --> cooperatively_canceled: coop_cancel
        }
    }
    
    %% Dispute Resolution
    state "Dispute Resolution" as disp {
        active --> dispute: dispute
        waiting_release --> dispute: dispute
        settled_hold_invoice --> dispute: dispute
        dispute --> settled_by_admin: admin_settle
        dispute --> seller_refunded: admin_cancel
    }
    
    %% Terminal States
    state terminal_states {
        [*] --> success
        [*] --> canceled
        [*] --> cooperatively_canceled
        [*] --> seller_refunded
        [*] --> settled_by_admin
    }
```

---

## Implementation Details

### State Handlers

```typescript
const stateHandlers: Record<OrderState, (order: Order) => Promise<void>> = {
  async pending(order) {
    // Notify potential takers
    await notifyPotentialTakers(order);
  },
  
  async waiting_payment(order) {
    // Start payment timeout
    startTimeout(order.id, 'waiting_payment', 15 * 60 * 1000);
  },
  
  async waiting_buyer_invoice(order) {
    // Request invoice from buyer
    await requestBuyerInvoice(order);
  },
  
  // ... other state handlers ...
  
  async payment_failed(order) {
    if ((order.retry_count || 0) >= MAX_RETRIES) {
      await notifyAdmin(`Payment failed after ${MAX_RETRIES} retries for order ${order.id}`);
      return;
    }
    // Schedule retry with exponential backoff
    const delay = Math.min(1000 * 60 * Math.pow(2, order.retry_count || 0), 3600000);
    setTimeout(() => retryPayment(order.id), delay);
  }
};
```

### State-Specific Notes

### Payment Failed State
- The `payment_failed` state is not terminal
- Mostro will automatically retry payment 3 times with exponential backoff
- After max retries, the system enters a terminal `payment_failed` state
- Manual admin intervention is required for recovery

### Terminal States
1. `success`: Order completed successfully
2. `canceled`: Order canceled by user or admin
3. `cooperatively_canceled`: Order canceled by mutual agreement
4. `seller_refunded`: Seller refunded by admin
5. `settled_by_admin`: Dispute resolved by admin
6. `payment_failed`: Terminal state after max retries

### Cooperative Cancellation
- Requires both buyer and seller agreement
- Available in `active`, `waiting_release`, and `settled_hold_invoice` states
- Results in `cooperatively_canceled` state
- Funds are returned according to the current state

## Testing Strategy

1. **Unit Tests**: Test each transition with valid and invalid states
2. **Integration Tests**: Test complete order lifecycle scenarios
3. **Property-Based Tests**: Generate random sequences of events to verify invariants
4. **Concurrency Tests**: Ensure thread safety with concurrent state transitions
5. **Recovery Tests**: Verify state machine can recover from crashes

## Performance Considerations

1. **State Storage**: Use efficient serialization for order state
2. **Caching**: Cache frequently accessed orders in memory
3. **Batching**: Batch database operations where possible
4. **Indexing**: Ensure proper database indexes for state queries
5. **Monitoring**: Track state transition times and error rates

## References
- Derived from protocol documentation and event/action flows in the Mostro repo.
- For more, see: [Mostro Protocol Documentation](https://mostro.network/protocol/)

## Version History
## Implementation Notes

1. **State Transitions**: All state transitions should be atomic operations to prevent race conditions.
2. **Persistence**: The order state must be persisted after each transition.
3. **Idempotency**: Handlers should be idempotent to handle duplicate events gracefully.
4. **Validation**: Validate all state transitions against the defined rules.
5. **Dispute Handling**: Support both buyer and seller initiated disputes with proper state tracking.
6. **Admin Actions**: Implement proper authorization for admin actions.
7. **Expiration**: Handle order expiration based on the `expires_at` field.

## Changelog

- 2025-06-18: Updated to reflect mostro-core implementation
- 2025-06-18: Enhanced with detailed state definitions and improved diagram
- 2025-06-18: Added TypeScript types and implementation considerations

## Example Implementation

```typescript
class OrderFSM {
  private state: OrderState;
  private order: Order;
  
  constructor(initialOrder: Order) {
    this.order = { ...initialOrder };
    this.state = initialOrder.state;
  }
  
  async dispatch(action: Action): Promise<{ success: boolean; error?: string }> {
    const transition = this.findTransition(action);
    if (!transition) {
      return { success: false, error: 'Invalid transition' };
    }
    
    try {
      // Apply any side effects
      if (transition.action) {
        const updates = await transition.action(this.order, action);
        Object.assign(this.order, updates);
      }
      
      // Update state
      this.state = transition.to;
      this.order.state = transition.to;
      this.order.updated_at = Date.now();
      
      // Persist changes
      await this.persistState();
      
      // Trigger any state-specific behavior
      await this.enterState();
      
      return { success: true };
    } catch (error) {
      return { success: false, error: error.message };
    }
  }
  
  private findTransition(action: Action): Transition | undefined {
    return transitions.find(t => 
      (Array.isArray(t.from) ? t.from.includes(this.state) : t.from === this.state) &&
      t.event === action.type &&
      (!t.guard || t.guard(this.order, action))
    );
  }
  
  private async enterState(): Promise<void> {
    const handler = stateHandlers[this.state];
    if (handler) {
      await handler(this.order);
    }
  }
  
  private async persistState(): Promise<void> {
    // Implementation depends on your storage solution
  }
}
```
