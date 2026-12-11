# DispositionAutoFuel

The transaction fee payment mode for a compliance disposition (refund or isolation). Fee Station currently supports transactions made with MPC Wallets on EVM-compatible chains, TRON, and Solana. For more details, refer to [Fee Station](https://manuals.cobo.com/en/portal/fee-station/introduction).  - `ProActiveAutoFuel`: Always use Fee Station to pay the transaction fee for the disposition. - `DisableAutoFuel`: Do not use Fee Station. The transaction fee is paid by the source address of the disposition transaction, which must therefore hold sufficient native token to cover it.  If this parameter is **not specified**, the disposition uses the organization's Fee Station preference configured in Cobo Portal (the same behavior as `UsePortalPreference` for transfers).  If the disposition is made from a wallet or chain that does not support Fee Station, `auto_fuel` is ignored and the transaction fee is paid by the source address. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


