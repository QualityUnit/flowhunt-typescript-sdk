# RunnerRegisterRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | User-friendly label for this runner (e.g. \&#39;laptop\&#39;, \&#39;CI box\&#39;). | [default to undefined]
**working_directory** | **string** | Absolute path on the runner\&#39;s host that tasks should execute in. Set once at &#x60;flowhunt runner register --dir &lt;path&gt;&#x60; time. | [default to undefined]
**machine_fingerprint** | **string** |  | [optional] [default to undefined]
**detected_agents** | **Array&lt;string&gt;** | Agents the daemon detected on the host via &#x60;which&#x60;. The runner\&#39;s stored &#x60;kind&#x60; is derived from the first valid &#x60;RunnerKind&#x60; entry here so the CLI never has to declare its kind separately. | [optional] [default to undefined]

## Example

```typescript
import { RunnerRegisterRequest } from 'flowhunt';

const instance: RunnerRegisterRequest = {
    name,
    working_directory,
    machine_fingerprint,
    detected_agents,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
