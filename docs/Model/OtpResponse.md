# OtpResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**otp_id** | **string** |  |
**status** | [**\OtpCom\Sdk\Model\Status**](Status.md) | An OTP that was not verified before expires_at reads expired. |
**channel** | [**\OtpCom\Sdk\Model\Channel**](Channel.md) | Channel the OTP was dispatched on; null until routed. |
**masked_recipient** | **string** | Recipient with the middle digits masked. |
**expires_at** | **\DateTime** | When this OTP expires. |
**resend_available_at** | **\DateTime** | When a resend will be accepted. A hint, not a promise: a channel disabled since the send can refuse where this said available. Null when the OTP can no longer be resent at all (resolved, expired, or out of attempts). |
**action_url** | **string** | WhatsApp link the user opens: they send us the prefilled message and we reply with the code over WhatsApp (completion \&quot;code\&quot;) or approve the OTP on that message (completion \&quot;inbound\&quot;). Present only when dispatched on the whatsapp channel; null otherwise. Null under the template mode, where the code is pushed directly and the flow is the same as SMS. | [optional]
**completion** | [**\OtpCom\Sdk\Model\Completion**](Completion.md) | How this OTP completes. \&quot;code\&quot;: the user enters the code and you call POST /otp/verify. \&quot;inbound\&quot;: the user opens action_url and sends the prefilled WhatsApp message; that message approves the OTP, no code is sent. Poll GET /otp/:id or take the otp.approved webhook. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
