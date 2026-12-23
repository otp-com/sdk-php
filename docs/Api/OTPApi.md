# OtpCom\Sdk\OTPApi

Send, verify, resend, and check one-time passwords.

All URIs are relative to https://api.otp.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getOtpStatus()**](OTPApi.md#getOtpStatus) | **GET** /api/v1/otp/{otp_id} | Fetch the current status of an OTP. |
| [**resendOtp()**](OTPApi.md#resendOtp) | **POST** /api/v1/otp/resend | Resend a pending OTP, escalating the channel if configured. |
| [**sendOtp()**](OTPApi.md#sendOtp) | **POST** /api/v1/otp/send | Start an OTP: routes a channel (unless you pin one) and dispatches the code. |
| [**verifyOtp()**](OTPApi.md#verifyOtp) | **POST** /api/v1/otp/verify | Verify a code against a pending OTP. |


## `getOtpStatus()`

```php
getOtpStatus($otp_id): \OtpCom\Sdk\Model\OtpStatusResponse
```

Fetch the current status of an OTP.

status is one of pending, approved, failed, expired. Under completion \"inbound\" this is how you learn the approval without the webhook: poll it every 3 to 5 seconds until status leaves pending.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = OtpCom\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OtpCom\Sdk\Api\OTPApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otp_id = 'otp_id_example'; // string

try {
    $result = $apiInstance->getOtpStatus($otp_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OTPApi->getOtpStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **otp_id** | **string**|  | |

### Return type

[**\OtpCom\Sdk\Model\OtpStatusResponse**](../Model/OtpStatusResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resendOtp()`

```php
resendOtp($resend_request): \OtpCom\Sdk\Model\OtpResponse
```

Resend a pending OTP, escalating the channel if configured.

Moves the OTP to the next channel of your routing order, to the channel you name, or repeats the last one once the order is exhausted, and dispatches again; the response has the same shape as send. completion follows the channel: leaving WhatsApp for a code channel sets it back to \"code\"; landing on WhatsApp in a link mode returns an action_url, and an OTP already in a link mode gets the same link back.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = OtpCom\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OtpCom\Sdk\Api\OTPApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$resend_request = new \OtpCom\Sdk\Model\ResendRequest(); // \OtpCom\Sdk\Model\ResendRequest

try {
    $result = $apiInstance->resendOtp($resend_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OTPApi->resendOtp: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **resend_request** | [**\OtpCom\Sdk\Model\ResendRequest**](../Model/ResendRequest.md)|  | |

### Return type

[**\OtpCom\Sdk\Model\OtpResponse**](../Model/OtpResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `sendOtp()`

```php
sendOtp($send_request, $idempotency_key): \OtpCom\Sdk\Model\OtpResponse
```

Start an OTP: routes a channel (unless you pin one) and dispatches the code.

Routing picks the channel from the app config, unless the request pins one with channel. The response tells you how this OTP completes. completion \"code\": the code was delivered (SMS, email, Telegram, or WhatsApp under the template mode), the user enters it and you call POST /otp/verify. On WhatsApp in a link mode the code is not sent yet: action_url is a wa.me link the user opens to send us a prefilled message; under completion \"code\" we reply to that message with the code, under completion \"inbound\" the message itself approves the OTP, there is no code, and you learn the outcome by polling GET /otp/:id or from the otp.approved webhook. Which WhatsApp mode applies is configured per account. Sandbox OTPs always complete with \"code\": on WhatsApp they still return a sample action_url so you can see the shape, but nothing inbound happens; verify with the sandbox code. Outside sandbox, action_url is null whenever no link is involved.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = OtpCom\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OtpCom\Sdk\Api\OTPApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$send_request = new \OtpCom\Sdk\Model\SendRequest(); // \OtpCom\Sdk\Model\SendRequest
$idempotency_key = 'idempotency_key_example'; // string | Replay the prior response for a repeated request; a reused key with a different body is a 409.

try {
    $result = $apiInstance->sendOtp($send_request, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OTPApi->sendOtp: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **send_request** | [**\OtpCom\Sdk\Model\SendRequest**](../Model/SendRequest.md)|  | |
| **idempotency_key** | **string**| Replay the prior response for a repeated request; a reused key with a different body is a 409. | [optional] |

### Return type

[**\OtpCom\Sdk\Model\OtpResponse**](../Model/OtpResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `verifyOtp()`

```php
verifyOtp($verify_request): \OtpCom\Sdk\Model\VerifyResponse
```

Verify a code against a pending OTP.

matched is true only on the correct code. An expired or failed OTP answers 200 with that status and matched false, not an error. An OTP with completion \"inbound\" has no code: while it is pending a verify call never matches and spends an attempt (enough wrong calls fail it); once the inbound message has approved it, any verify call simply reports the approved OTP. Wait for the approval instead.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: bearerAuth
$config = OtpCom\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OtpCom\Sdk\Api\OTPApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$verify_request = new \OtpCom\Sdk\Model\VerifyRequest(); // \OtpCom\Sdk\Model\VerifyRequest

try {
    $result = $apiInstance->verifyOtp($verify_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OTPApi->verifyOtp: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **verify_request** | [**\OtpCom\Sdk\Model\VerifyRequest**](../Model/VerifyRequest.md)|  | |

### Return type

[**\OtpCom\Sdk\Model\VerifyResponse**](../Model/VerifyResponse.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
