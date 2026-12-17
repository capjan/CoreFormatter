# CoreFormatter

Format measurements with SI prefixes. The magnitude selects the prefix and the formatted value keeps its sign.

```swift
import CoreFormatter

let voltage = SiNumberFormatter(unitSymbol: "V")
voltage.fractionDigits = 0
print(voltage.string(for: -1234)) // -1 kV
```
