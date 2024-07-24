ShippingRates supports requesting a single rate from UPS and USPS. To do so, include the rate description as a parameter of the provider constructor.

```CSHARP
rateManager.AddProvider(new UPSProvider(upsLicenseNumber, upsUserId, upsPassword, "UPS Ground"));
rateManager.AddProvider(new USPSProvider(uspsUserId, "Priority Mail"));
````

A list of valid shipping methods for UPS can be found [here](https://github.com/alexeybusygin/ShippingRates/blob/5a0257fd35bfaeef0911609fb456cf8b1b8f569f/ShippingRates/ShippingProviders/UPSProvider.cs#L18).
And a list of valid shipping methods for USPS can be found [here](https://github.com/alexeybusygin/ShippingRates/blob/5a0257fd35bfaeef0911609fb456cf8b1b8f569f/ShippingRates/ShippingProviders/USPSProvider.cs#L25).