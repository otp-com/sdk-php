# VerifyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**otp_id** | **string** |  |
**status** | [**\OtpCom\Sdk\Model\Status**](Status.md) | An OTP that was not verified before expires_at reads expired. |
**matched** | **bool** | Whether the submitted code matched. |
**attempts_remaining** | **int** | Verify attempts left on this OTP, so you can warn before the last one. Null once the OTP is resolved. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
