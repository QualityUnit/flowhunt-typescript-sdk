# PaymentMethodKind

What kind of payment a shop\'s own payment-method name denotes.  The kind, paired with ``OrderState``, is what decides whether an order earned money. Getting it wrong inflates revenue by the value of every unpaid order, so it is explicit configuration per shop rather than a pattern match over payment titles.

## Enum

* `Unmapped` (value: `'unmapped'`)

* `Cod` (value: `'cod'`)

* `PrepaidTransfer` (value: `'prepaid_transfer'`)

* `CardOnline` (value: `'card_online'`)

* `Wallet` (value: `'wallet'`)

* `Other` (value: `'other'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
