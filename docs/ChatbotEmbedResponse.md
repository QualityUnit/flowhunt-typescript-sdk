# ChatbotEmbedResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** | Workspace id | [default to undefined]
**chatbot_id** | **string** | Chatbot id | [default to undefined]
**title** | **string** | Tenant name | [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**flow_id** | **string** |  | [optional] [default to undefined]
**status** | [**ChatbotStatus**](ChatbotStatus.md) |  | [default to undefined]
**url_suffix** | **string** |  | [optional] [default to undefined]
**theme** | **string** |  | [optional] [default to undefined]
**max_window_size** | **string** |  | [optional] [default to undefined]
**max_window_height** | **string** |  | [optional] [default to undefined]
**msg_rpm** | **number** |  | [optional] [default to undefined]
**msg_ip_rpm** | **number** |  | [optional] [default to undefined]
**ratelimit_msg** | **string** |  | [optional] [default to undefined]
**chatbot_description** | **string** |  | [optional] [default to undefined]
**show_chatbot_header** | **boolean** |  | [optional] [default to undefined]
**chat_bubble_bg_color** | **string** |  | [optional] [default to undefined]
**chat_bubble_icon_color** | **string** |  | [optional] [default to undefined]
**primary_color** | **string** |  | [optional] [default to undefined]
**text_color** | **string** |  | [optional] [default to undefined]
**chat_bubble_img_url** | **string** |  | [optional] [default to undefined]
**chatbot_theme** | **string** |  | [optional] [default to undefined]
**chatbot_position** | **string** |  | [optional] [default to undefined]
**text_direction** | **string** |  | [optional] [default to undefined]
**message_placeholder** | **string** |  | [optional] [default to undefined]
**chatbot_header_text** | **string** |  | [optional] [default to undefined]
**chatbot_header_logo_url** | **string** |  | [optional] [default to undefined]
**assistant_avatar_image_url** | **string** |  | [optional] [default to undefined]
**remove_branding** | **boolean** |  | [optional] [default to undefined]
**chatbot_style** | **string** |  | [optional] [default to undefined]
**search_button_text** | **string** |  | [optional] [default to undefined]
**search_input_placeholder** | **string** |  | [optional] [default to undefined]
**search_button_inside_input** | **boolean** |  | [optional] [default to undefined]
**search_input_border_color** | **string** |  | [optional] [default to undefined]
**search_input_background_color** | **string** |  | [optional] [default to undefined]
**search_input_text_color** | **string** |  | [optional] [default to undefined]
**search_input_border_radius** | **number** |  | [optional] [default to undefined]
**search_button_background_color** | **string** |  | [optional] [default to undefined]
**search_button_text_color** | **string** |  | [optional] [default to undefined]
**search_sample_queries** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**session_message_history** | **boolean** |  | [optional] [default to undefined]
**show_embed_close_button** | **boolean** |  | [optional] [default to undefined]
**chatbot_bubble_size** | **number** |  | [optional] [default to undefined]
**message_header_logo_url** | **string** |  | [optional] [default to undefined]
**popup_messages** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**popup_messages_delay** | **number** |  | [optional] [default to undefined]
**language** | **string** |  | [optional] [default to undefined]
**max_input_characters** | **number** |  | [optional] [default to undefined]
**handoff_targets** | **Array&lt;string&gt;** | Live-chat handoff script URLs and keys configured in the chatbot agent\&#39;s human-handoff steps. The widget starts only these handoffs. | [optional] [default to undefined]

## Example

```typescript
import { ChatbotEmbedResponse } from 'flowhunt';

const instance: ChatbotEmbedResponse = {
    workspace_id,
    chatbot_id,
    title,
    description,
    flow_id,
    status,
    url_suffix,
    theme,
    max_window_size,
    max_window_height,
    msg_rpm,
    msg_ip_rpm,
    ratelimit_msg,
    chatbot_description,
    show_chatbot_header,
    chat_bubble_bg_color,
    chat_bubble_icon_color,
    primary_color,
    text_color,
    chat_bubble_img_url,
    chatbot_theme,
    chatbot_position,
    text_direction,
    message_placeholder,
    chatbot_header_text,
    chatbot_header_logo_url,
    assistant_avatar_image_url,
    remove_branding,
    chatbot_style,
    search_button_text,
    search_input_placeholder,
    search_button_inside_input,
    search_input_border_color,
    search_input_background_color,
    search_input_text_color,
    search_input_border_radius,
    search_button_background_color,
    search_button_text_color,
    search_sample_queries,
    session_message_history,
    show_embed_close_button,
    chatbot_bubble_size,
    message_header_logo_url,
    popup_messages,
    popup_messages_delay,
    language,
    max_input_characters,
    handoff_targets,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
