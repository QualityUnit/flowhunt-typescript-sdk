# WorkspaceInvitationResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invitation_id** | **string** | Invitation ID | [default to undefined]
**workspace_id** | **string** | Workspace ID | [default to undefined]
**workspace_name** | **string** | Name of the workspace | [default to undefined]
**kind** | [**WorkspaceInvitationKind**](WorkspaceInvitationKind.md) | member: join the workspace; ownership: become its owner | [default to undefined]
**role** | [**Role**](Role.md) | Role granted on acceptance (O for ownership invitations) | [default to undefined]
**invitee_user_id** | **string** | Invited user ID | [default to undefined]
**invitee_email** | **string** | Email of the invited user | [default to undefined]
**invitee_name** | **string** |  | [optional] [default to undefined]
**invited_by_name** | **string** |  | [optional] [default to undefined]
**invited_by_email** | **string** |  | [optional] [default to undefined]
**created_at** | **string** | When the invitation was sent | [default to undefined]
**expires_at** | **string** | When the invitation expires | [default to undefined]
**expired** | **boolean** | Whether the invitation has expired | [default to undefined]

## Example

```typescript
import { WorkspaceInvitationResponse } from 'flowhunt';

const instance: WorkspaceInvitationResponse = {
    invitation_id,
    workspace_id,
    workspace_name,
    kind,
    role,
    invitee_user_id,
    invitee_email,
    invitee_name,
    invited_by_name,
    invited_by_email,
    created_at,
    expires_at,
    expired,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
