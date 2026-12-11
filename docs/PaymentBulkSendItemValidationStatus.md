# PaymentBulkSendItemValidationStatus

The current validation status of the bulk send item. Possible values include: - `Pending`: The bulk send item has not yet been validated. - `Validated`: The receiving address passed the pre-execution check. If the address has not been added to a [destination](https://www.cobo.com/payments/en/guides/destinations), it only needs to be valid. If it has been added to a destination, it must be valid and, if KYA screening ran when it was added, its risk level must be low or unscreened. This does not mean the transfer passed compliance checks: KYT screening of the transfer happens after the item is submitted for execution. The value stays `Validated` even if the item later fails; check `status` for the outcome. - `ValidationFailed`: The receiving address is invalid, or it has been added to a destination and its KYA risk level from that screening is medium or high. The bulk send item cannot be processed. - `NotExecuted`: The bulk send was rejected or revoked during approval, so the bulk send item was never validated. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


