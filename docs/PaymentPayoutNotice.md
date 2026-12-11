# PaymentPayoutNotice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**notice_url** | **str** | The URL of the payout notice. | 

## Example

```python
from cobo_waas2.models.payment_payout_notice import PaymentPayoutNotice

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentPayoutNotice from a JSON string
payment_payout_notice_instance = PaymentPayoutNotice.from_json(json)
# print the JSON string representation of the object
print(PaymentPayoutNotice.to_json())

# convert the object into a dict
payment_payout_notice_dict = payment_payout_notice_instance.to_dict()
# create an instance of PaymentPayoutNotice from a dict
payment_payout_notice_from_dict = PaymentPayoutNotice.from_dict(payment_payout_notice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


