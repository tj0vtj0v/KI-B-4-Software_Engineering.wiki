## Testing Strategy Overview

### General Testing Approach: White-Box Testing

Most functions and procedures in this project involve minimal or no complex calculations and are often tightly coupled with hardware or side effects, making them difficult to test purely by output. For these cases, we primarily use a **white-box testing** approach. This method focuses on verifying the internal logic, control flow, and state changes by inspecting code paths, conditions, and branches to ensure correctness and robustness.

White-box testing suits these procedures well since the logic is mostly straightforward, and the tests aim to confirm that each branch and condition behaves as expected.

---

### When Calculations Are Performed: Black-Box Testing with Equivalence Class Analysis

For functions that perform mathematical calculations or transformations, a **black-box testing** approach is adopted. Here, the focus is on inputs and outputs without regard to the internal implementation.

The main technique used is **equivalence class partitioning**, which divides input values into classes expected to behave similarly, allowing efficient coverage of input ranges with representative test cases. This method ensures the function behaves correctly across all relevant value ranges and boundary conditions.

---

## `magnetron_temp_to_power_share`

Located in class [CoolingFanController](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/tree/main/src/components/cooling/CoolingFanController.py).

The function `magnetron_temp_to_power_share` calculates the power share of a magnetron based on its temperature input. Because it performs piecewise linear calculations depending on temperature ranges, it is well-suited for black-box equivalence class testing.

### Function Overview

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
This method maps the magnetron temperature to a power share using piecewise linear segments.

### Equivalence Class Partitioning

| **Equivalence Class (EC)** | **Description**              | **Input Range**           | **Expected Output**                        |
|----------------------------|------------------------------|--------------------------|-------------------------------------------|
| EC1 (Invalid)              | Below physical absolute zero | < -273.15                | 0.0 (treated same as any low input)       |
| EC2 (Valid)                | Low / Cold range             | <= 50.0                  | 0.0                                       |
| EC3 (Valid)                | Moderate heating range       | (50.0, 100.0]            | Linear increase from 0.0 to 0.25           |
| EC4 (Valid)                | High heating range           | (100.0, 150.0)           | Linear increase from 0.25 to just under 1.0 |
| EC5 (Valid)                | Saturated heat range         | >= 150.0                 | 1.0                                       |

### Boundary Values and Representative Test Cases

| **Test Function**                                                                  | **Input** | **Expected Output** | **Rationale**                             |
|------------------------------------------------------------------------------------|----------:|---------------------|--------------------------------------------|
| test_magnetron_temp_to_power_share__ec1_invalid_below_absolute_zero__returns_zero() | -300.0    | 0.0                 | Physically invalid temperature, fail-safe |
| test_magnetron_temp_to_power_share__ec2_valid_zero_temp__returns_zero()           | 0.0       | 0.0                 | Lower bound of cold range (EC2)            |
| test_magnetron_temp_to_power_share__ec2_valid_at_50__returns_zero()               | 50.0      | 0.0                 | Boundary between EC2 and EC3                |
| test_magnetron_temp_to_power_share__ec3_valid_mid_range_75__returns_0_point_125() | 75.0      | 0.125               | Midpoint of moderate heating range (EC3)  |
| test_magnetron_temp_to_power_share__ec3_valid_at_100__returns_0_point_25()        | 100.0     | 0.25                | Upper boundary of EC3                       |
| test_magnetron_temp_to_power_share__ec4_valid_mid_range_125__returns_0_point_625()| 125.0     | 0.625               | Midpoint of high heating range (EC4)       |
| test_magnetron_temp_to_power_share__ec4_valid_just_below_150__returns_below_one() | 149.9     | ~0.9985              | Boundary case just below EC5                 |
| test_magnetron_temp_to_power_share__ec5_valid_at_150__returns_one()               | 150.0     | 1.0                 | Exact boundary of saturated range (EC5)    |
| test_magnetron_temp_to_power_share__ec5_valid_well_above_150__returns_one()       | 200.0     | 1.0                 | Typical saturated heat case                  |

### Coverage Considerations

- All equivalence classes are covered by tests.
- All boundary values and transitions between classes are tested.
- Physically invalid input (EC1) is tested to verify fail-safe behavior.
- Precision near boundaries (e.g., 149.9) is verified for floating-point correctness.

### Recommendations

- If the logic or temperature ranges change, revisit equivalence class boundaries.
- If side effects (e.g., logging, actuator responses) are added, update tests accordingly.
