# License API migration from previous Anyline versions

Starting with Anyline 26, we changed our point of initialization for the Anyline license in order to streamline our initialization process.

Simply put the Anyline license check once globally in your application and then initialize any of the components (ScanView, ScanPlugins, etc.) without the license key parameter.

## Anyline 25 and prior
```c#
await anylineScanView.InitAsync("path/to/config.json", "MY_LICENSE_KEY");
```

## Anyline 26+
```c#
// just once, preferrably in the main page
AnylineSDK.Init("MY_LICENSE_KEY");

...

// will only work when the license was initialized, otherwise throws an exception
await anylineScanView.InitAsync("path/to/config.json", "MY_LICENSE_KEY");
```