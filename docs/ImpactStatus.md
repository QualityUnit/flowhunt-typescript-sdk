# ImpactStatus

The request-wide outcome. ``OK`` still means \"measured\"; each window (and the year-over-year block) carries its own finer status -- a request can be ``OK`` with its ``after`` window ``pending_data``.

## Enum

* `Ok` (value: `'ok'`)

* `GeographyUnavailable` (value: `'geography_unavailable'`)

* `CurrencyConflict` (value: `'currency_conflict'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
