# Function: src.components.cooling.CoolingFanController.magnetron_temp_to_power_share

## Function Overview

The method:

```python
@staticmethod
def magnetron_temp_to_power_share(magnetron_temp: float) -> float:
    if magnetron_temp <= 50.0:
        return 0.0
    elif magnetron_temp <= 100.0:
        return (magnetron_temp - 50.0) / 200.0
    elif magnetron_temp < 150.0:
        return 0.25 + (magnetron_temp - 100.0) * 0.015
    else:
        return 1.0
```

This method calculates the power share of a magnetron based on its temperature. The mapping is piecewise linear across different intervals.

---

## Equivalence Class Partitioning

| **Equivalence Class (EC)** | **Description**              | **Input Range**           | **Expected Output**                        |
|----------------------------|------------------------------|----------------------------|---------------------------------------------|
| EC1 (Invalid)              | Below physical absolute zero | `< -273.15`                | `0.0` (treated same as any low input)       |
| EC2 (Valid)                | Low / Cold range             | `<= 50.0`                  | `0.0`                                       |
| EC3 (Valid)                | Moderate heating range       | `(50.0, 100.0]`            | Linear increase from `0.0` to `0.25`        |
| EC4 (Valid)                | High heating range           | `(100.0, 150.0)`           | Linear increase from `0.25` to just < `1.0` |
| EC5 (Valid)                | Saturated heat range         | `>= 150.0`                 | `1.0`                                       |

---

## Boundary Values and Representative Test Cases

Each equivalence class is tested with edge and mid-point values to ensure correct behavior and proper transitions between ranges.

| **Test Function**                                                                  | **Input** | **Expected Output** | **Rationale**                             |
|------------------------------------------------------------------------------------|----------:|---------------------:|--------------------------------------------|
| `test_magnetron_temp_to_power_share__ec1_invalid_below_absolute_zero__returns_zero()` | -300.0    | 0.0                  | Invalid class, temperature far below zero  |
| `test_magnetron_temp_to_power_share__ec2_valid_zero_temp__returns_zero()`          | 0.0       | 0.0                  | Lower bound of EC2                         |
| `test_magnetron_temp_to_power_share__ec2_valid_at_50__returns_zero()`              | 50.0      | 0.0                  | Boundary between EC2 and EC3               |
| `test_magnetron_temp_to_power_share__ec3_valid_mid_range_75__returns_0_point_125()`| 75.0      | 0.125                | Midpoint of EC3                            |
| `test_magnetron_temp_to_power_share__ec3_valid_at_100__returns_0_point_25()`       | 100.0     | 0.25                 | Upper boundary of EC3                      |
| `test_magnetron_temp_to_power_share__ec4_valid_mid_range_125__returns_0_point_625()`| 125.0     | 0.625                | Midpoint of EC4                            |
| `test_magnetron_temp_to_power_share__ec4_valid_just_below_150__returns_below_one()`| 149.9     | ~0.9985              | Boundary case just below EC5               |
| `test_magnetron_temp_to_power_share__ec5_valid_at_150__returns_one()`              | 150.0     | 1.0                  | Exact boundary of EC5                      |
| `test_magnetron_temp_to_power_share__ec5_valid_well_above_150__returns_one()`      | 200.0     | 1.0                  | Typical high-temperature case              |

---

## Coverage Considerations

- All equivalence classes are covered.
- All boundaries and transition points are tested.
- One test (`ec1`) covers a physically invalid case to check fail-safe behavior.
- Precision edge (`149.9`) ensures floating point transition to 1.0 is correct.

---

## Recommendations

- If future logic changes the mapping or temperature ranges, equivalence class boundaries must be revisited.
- If side effects are introduced (e.g., logging or actuator response), extend the tests accordingly.