### Initialization

### Camera handling

### Navigation events

### Result handling

```c#
public sealed partial class ScanPage : Page, IScanResultListener<ScanResult<ID>>
{
        public void OnResult(ScanResult<ID> result)
        {
                Debug.WriteLine($"(APP) Scan result: {result.Result}");
        }
}
```