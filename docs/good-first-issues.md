# Good first issues

No good-first issues are currently open.

The React wrapper (`packages/react`) that was listed here has shipped —
`<StellarFlowCheckout>` is fully implemented and tested. See
[`packages/react/src/index.tsx`](../packages/react/src/index.tsx) for the
component and [`packages/react/src/tests/react-wrapper.test.tsx`](../packages/react/src/tests/react-wrapper.test.tsx)
for the test suite.

Check the [issue tracker](https://github.com/joshuaodoh122-hub/stellarflow-checkout/issues)
for newly filed issues labelled `good first issue`.

---

## React wrapper — prop reference

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `apiUrl` | `string` | — | **Required.** Base URL of your StellarFlow server. |
| `fiatAmount` | `number` | — | **Required.** Amount in fiat currency the customer should pay. |
| `asset` | `'XLM' \| 'USDC'` | `'XLM'` | Stellar asset to request. |
| `label` | `string` | — | Human-readable label shown inside the widget. |
| `onPaid` | `(detail: PaidDetail) => void` | — | Called when `stellarflow:paid` fires. `detail.orderId` is the confirmed order. |
| `onReview` | `(detail: ReviewDetail) => void` | — | Called when `stellarflow:review` fires (underpayment, wrong asset, etc.). |
| `onError` | `(detail: ErrorDetail) => void` | — | Called when `stellarflow:error` fires (checkout creation failure, polling loss, submission error). |
| `onExpired` | `(detail: ExpiredDetail) => void` | — | Called when `stellarflow:expired` fires (quote TTL elapsed with no payment). |
| `theme` | `'light' \| 'dark'` | `'light'` | Visual theme applied to the widget modal via `data-theme`. |
| `strings` | `Partial<WidgetStrings>` | — | Override individual user-visible strings. JSON-serialised into `data-strings`. Unknown keys are ignored by the widget. |

### Exported types

```typescript
import type {
  PaidDetail,
  ReviewDetail,
  ErrorDetail,
  ExpiredDetail,
  WidgetStrings,
  StellarFlowCheckoutProps,
} from '@stellarflow/react';
```
