
# Sensor Monitor – Simulated Project

**Internship:** SWYNEX Embedded Systems  
**Task:** Task 1 – Define Interfaces

## 1. Project Overview

This project defines a virtual sensor interface for a simulated sensor monitoring system. It uses the supplied synthetic practice dataset to document sensor fields, data formats, units, assumptions, and validation rules.

## 2. Tools Used

- GitHub
- CSV files
- Markdown
- JSON (for sample input)

## 3. Project Files

| File | Description |
|---|---|
| `interface-spec.md` | Sensor interface definition, fields, formats, units, and assumptions |
| `processed-sensor-data.csv` | Processed sensor records with an additional threshold flag |
| `validation-results.csv` | Results of three validation tests |
| `validation-evidence.txt` | Text evidence of validation tests |
| `practice-data.csv` | Supplied synthetic input dataset |

## 4. Interface Overview

The interface uses six input fields:

- `sample_id`
- `timestamp`
- `sensor`
- `value`
- `threshold`
- `status`

Supported sensor types:
- Voltage – Volt (V)
- Current – Ampere (A)
- Temperature – Celsius (°C)

The units are documented assumptions because the supplied data dictionary does not specify physical units.

## 5. Processing

The processed dataset preserves the original six fields and adds:

`threshold_exceeded`

This field is calculated using:

`value > threshold`

The original status field is not changed by this calculation.

## 6. Validation

Three validation cases were performed:

1. Normal input – accepted.
2. Missing required value – rejected.
3. Unsupported sensor type – rejected.

All three test cases passed.

## 7. Assumptions and Limitations

- This is a simulated project, not a physical sensor deployment.
- All practice data is synthetic.
- Sensor units are assumptions.
- Threshold comparison uses a simple greater-than rule.
- The project is not intended for safety-critical applications.

## 8. Data Integrity

The supplied input dataset is kept separate from the processed output. The processed records are saved in a new CSV file.

## 9. Conclusion

The project demonstrates a documented virtual sensor interface, structured data processing, and basic validation using synthetic sensor data.
