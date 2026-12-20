# IntegrationSlug

A workspace integration\'s wire identifier.  ``str(slug)`` and ``f\"{slug}\"`` yield the value, not ``\"IntegrationSlug.NAME\"``. Python 3.11 changed ``Enum.__str__`` for mixin enums, which silently turned every f-string of a member into a Python repr — that is how ~20 integration handlers ended up putting ``?integration=IntegrationSlug.SHOPIFY_INTEGRATION`` in their redirect URLs, and how #5637 broke the post-OAuth modal. Restoring ``str`` semantics here fixes those sites and any added later, instead of asking every caller to remember ``.value``.

## Enum

* `ShopifyIntegration` (value: `'shopify_integration'`)

* `SlackIntegration` (value: `'slack_integration'`)

* `HubspotIntegration` (value: `'hubspot_integration'`)

* `LiveagentIntegration` (value: `'liveagent_integration'`)

* `HubspotWidgetIntegration` (value: `'hubspot_widget_integration'`)

* `LivechatIntegration` (value: `'livechat_integration'`)

* `SmartsuppIntegration` (value: `'smartsupp_integration'`)

* `FreshchatIntegration` (value: `'freshchat_integration'`)

* `TawkIntegration` (value: `'tawk_integration'`)

* `GoogleIntegration` (value: `'google_integration'`)

* `WordpressIntegration` (value: `'wordpress_integration'`)

* `GmailIntegration` (value: `'gmail_integration'`)

* `InstagramIntegration` (value: `'instagram_integration'`)

* `TiktokIntegration` (value: `'tiktok_integration'`)

* `MicrosoftOutlookIntegration` (value: `'microsoft_outlook_integration'`)

* `MicrosoftIntegration` (value: `'microsoft_integration'`)

* `OdooIntegration` (value: `'odoo_integration'`)

* `AtlassianTokenIntegration` (value: `'atlassian_token_integration'`)

* `AtlassianOauthIntegration` (value: `'atlassian_oauth_integration'`)

* `BizniswebIntegration` (value: `'biznisweb_integration'`)

* `WoocommerceIntegration` (value: `'woocommerce_integration'`)

* `StripeIntegration` (value: `'stripe_integration'`)

* `PrestashopIntegration` (value: `'prestashop_integration'`)

* `UpgatesIntegration` (value: `'upgates_integration'`)

* `ShoptetIntegration` (value: `'shoptet_integration'`)

* `Bitrix24Integration` (value: `'bitrix24_integration'`)

* `ApiSportsIntegration` (value: `'api_sports_integration'`)

* `GithubIntegration` (value: `'github_integration'`)

* `PowerbiIntegration` (value: `'powerbi_integration'`)

* `BexioIntegration` (value: `'bexio_integration'`)

* `MailchimpIntegration` (value: `'mailchimp_integration'`)

* `LinkedinIntegration` (value: `'linkedin_integration'`)

* `Magento2Integration` (value: `'magento2_integration'`)

* `AlpacaIntegration` (value: `'alpaca_integration'`)

* `PolygonIntegration` (value: `'polygon_integration'`)

* `PostaffiliateproIntegration` (value: `'postaffiliatepro_integration'`)

* `ZohoIntegration` (value: `'zoho_integration'`)

* `TelegramIntegration` (value: `'telegram_integration'`)

* `AirtableIntegration` (value: `'airtable_integration'`)

* `WixIntegration` (value: `'wix_integration'`)

* `ChameleoonIntegration` (value: `'chameleoon_integration'`)

* `NotionIntegration` (value: `'notion_integration'`)

* `AbraIntegration` (value: `'abra_integration'`)

* `ZendeskIntegration` (value: `'zendesk_integration'`)

* `GitlabIntegration` (value: `'gitlab_integration'`)

* `ClickupIntegration` (value: `'clickup_integration'`)

* `AsanaIntegration` (value: `'asana_integration'`)

* `SalesforceIntegration` (value: `'salesforce_integration'`)

* `FinstatIntegration` (value: `'finstat_integration'`)

* `VimeoIntegration` (value: `'vimeo_integration'`)

* `ProductFruitsIntegration` (value: `'product_fruits_integration'`)

* `FacebookAdsIntegration` (value: `'facebook_ads_integration'`)

* `KlaviyoIntegration` (value: `'klaviyo_integration'`)

* `SmtpMailIntegration` (value: `'smtp_mail_integration'`)

* `S3Integration` (value: `'s3_integration'`)

* `OpenaiAdsIntegration` (value: `'openai_ads_integration'`)

* `ClarityIntegration` (value: `'clarity_integration'`)

* `BingWebmastersIntegration` (value: `'bing_webmasters_integration'`)

* `BingAdsIntegration` (value: `'bing_ads_integration'`)

* `GoogleCalendarIntegration` (value: `'google_calendar_integration'`)

* `GoogleAdsIntegration` (value: `'google_ads_integration'`)

* `GoogleDocsIntegration` (value: `'google_docs_integration'`)

* `GoogleDriveIntegration` (value: `'google_drive_integration'`)

* `GoogleSheetsIntegration` (value: `'google_sheets_integration'`)

* `GoogleTasksIntegration` (value: `'google_tasks_integration'`)

* `GoogleMeetIntegration` (value: `'google_meet_integration'`)

* `GoogleSlidesIntegration` (value: `'google_slides_integration'`)

* `GoogleSearchConsoleIntegration` (value: `'google_search_console_integration'`)

* `GoogleBigqueryIntegration` (value: `'google_bigquery_integration'`)

* `GoogleAnalyticsIntegration` (value: `'google_analytics_integration'`)

* `MicrosoftCalendarIntegration` (value: `'microsoft_calendar_integration'`)

* `MicrosoftExcelIntegration` (value: `'microsoft_excel_integration'`)

* `MicrosoftOnedriveIntegration` (value: `'microsoft_onedrive_integration'`)

* `MicrosoftSharepointIntegration` (value: `'microsoft_sharepoint_integration'`)

* `MicrosoftOnenoteIntegration` (value: `'microsoft_onenote_integration'`)

* `MicrosoftTodoIntegration` (value: `'microsoft_todo_integration'`)

* `MicrosoftPlannerIntegration` (value: `'microsoft_planner_integration'`)

* `MicrosoftOutlookContactsIntegration` (value: `'microsoft_outlook_contacts_integration'`)

* `MicrosoftTeamsIntegration` (value: `'microsoft_teams_integration'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
