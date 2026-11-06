# BatchWindowStatus

One window\'s status in the compact batch response.  Adds ``NOT_APPLICABLE`` to the single endpoint\'s ``WindowStatus`` (a lead-up window that does not exist because the event\'s kind default -- or an explicit request -- is zero lead days) and folds the request-wide ``GEOGRAPHY_UNAVAILABLE`` in alongside it, since a batch item has no separate top-level status to carry it.

## Enum

* `Ok` (value: `'ok'`)

* `PendingData` (value: `'pending_data'`)

* `InsufficientCoverage` (value: `'insufficient_coverage'`)

* `GeographyUnavailable` (value: `'geography_unavailable'`)

* `NotApplicable` (value: `'not_applicable'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
