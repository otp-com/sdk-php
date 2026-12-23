# OtpStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**otp_id** | **string** |  |
**status** | [**\OtpCom\Sdk\Model\Status**](Status.md) | An OTP that was not verified before expires_at reads expired. |
**masked_recipient** | **string** | Recipient with the middle digits masked. |
**expires_at** | **\DateTime** | When this OTP expires, so a resume can rebuild its countdown. |
**completion** | [**\OtpCom\Sdk\Model\Completion**](Completion.md) | How this OTP completes. \&quot;code\&quot;: the user enters the code and you call POST /otp/verify. \&quot;inbound\&quot;: the user opens action_url and sends the prefilled WhatsApp message; that message approves the OTP, no code is sent. Poll GET /otp/:id or take the otp.approved webhook. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
