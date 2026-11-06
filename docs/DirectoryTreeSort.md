# DirectoryTreeSort

Sortable columns of a directory row.  Every numeric column the read returns is here, so the tree sorts by any of them at any depth. ``CLICKS_CHANGE`` only orders meaningfully when a comparison window was asked for; without one it is NULL on every row, and the tie-break on ``directory`` is what the level then falls back to.  The two per-URL members are ratios of columns the row already carries rather than columns of their own: they are what tells a thin section apart from a small one, and sorting on them is the whole point of showing them.  The three ``DELTA_*`` members order by the size of the move against the comparison window, either way, so the directories that moved most come first whether they grew or died. Like ``CLICKS_CHANGE`` they need a comparison.

## Enum

* `Directory` (value: `'directory'`)

* `UrlCount` (value: `'url_count'`)

* `Impressions` (value: `'impressions'`)

* `Clicks` (value: `'clicks'`)

* `Ctr` (value: `'ctr'`)

* `AveragePosition` (value: `'average_position'`)

* `PaidClicks` (value: `'paid_clicks'`)

* `PaidImpressions` (value: `'paid_impressions'`)

* `ClicksChange` (value: `'clicks_change'`)

* `ClicksPerUrl` (value: `'clicks_per_url'`)

* `ImpressionsPerUrl` (value: `'impressions_per_url'`)

* `DeltaClicks` (value: `'delta_clicks'`)

* `DeltaImpressions` (value: `'delta_impressions'`)

* `DeltaClicksPerUrl` (value: `'delta_clicks_per_url'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
