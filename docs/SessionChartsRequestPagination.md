# SessionChartsRequestPagination

Cursor for the next page; \'limit\' is the page size. Omit it for the first page. For the next page send the last returned session\'s \'created_at\' as \'sorting_key_value\' and its \'chatbot_id\' as \'scroll_id\' (\'flow_id\' when \'flow_id\' is set).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sorting_key_value** | **string** |  | [optional] [default to undefined]
**scroll_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SessionChartsRequestPagination } from 'flowhunt';

const instance: SessionChartsRequestPagination = {
    sorting_key_value,
    scroll_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
