# SearchLengthBand

How many words a search had once its operators were removed.  Bands rather than a raw count: the distribution is what carries the reading (\"these are sentences, not keywords\"), and a histogram with one column per integer word count is noise at the tail. ``w0`` is a real case rather than a rounding of one, a search that was nothing but a site scope.

## Enum

* `W0` (value: `'w0'`)

* `W12` (value: `'w1_2'`)

* `W34` (value: `'w3_4'`)

* `W56` (value: `'w5_6'`)

* `W79` (value: `'w7_9'`)

* `W1014` (value: `'w10_14'`)

* `W15Plus` (value: `'w15_plus'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
