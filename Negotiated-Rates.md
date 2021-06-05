Service providers need some setup to return negotiated rates.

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

## DHL

For DHL you need to provide `PaymentAccountNumber` in the `DHLProviderConfiguration`:

```
var dhlConfiguration = new DHLProviderConfiguration(dhlSiteId, dhlPassword, useProduction: true)
{
   PaymentAccountNumber = "111"
};
rateManager.AddProvider(new DHLProvider(dhlConfiguration));
```