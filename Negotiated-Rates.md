# Negotiated Rates

## UPS

For UPS you need to provide `ShipperNumber` in the constructor and set the `UseNegotiatedRates` field (default `timeout` value is 10 and `serviceDescription` can be an empty string):

```
rateManager.AddProvider(new UPSProvider(
    upsLicenseNumber,
    upsUserId,
    upsPassword,
    timeout,
    serviceDescription,
    shipperNumber: "111")
{
    UseNegotiatedRates = true
});
```