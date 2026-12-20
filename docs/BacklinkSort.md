# BacklinkSort

Allowlisted orderings for the backlink audit table.  The two organic orderings are answered from the warehouse rather than the backlink row, so they cost a grouped page read the default ordering does not, and the last status change is answered from the check history. See ``AmICitedBacklinkApplicationService.list_for_domain``.

## Enum

* `Created` (value: `'created'`)

* `LastChecked` (value: `'last_checked'`)

* `LastChange` (value: `'last_change'`)

* `Clicks` (value: `'clicks'`)

* `Impressions` (value: `'impressions'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
