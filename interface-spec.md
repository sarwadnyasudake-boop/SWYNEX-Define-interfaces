# Sensor Monitor – Interface Specification

**Project:** SWYNEX Embedded Systems Internship – Task 1  
**Task:** Define Interfaces  
**Project type:** Simulated sensor monitor  
**Input:** `practice-data.csv` (24 synthetic practice records)

## 1. Purpose

This document defines the interface for the simulated sensor monitor. It specifies the supported virtual sensors, input fields, formats, assumed units, and validation rules. It does not describe or control physical hardware.

## 2. Virtual sensor interface

The system accepts readings from these virtual sensor types:

| Sensor name | Assumed unit | Meaning |
|---|---|---|
| `voltage` | Volt (V) | Simulated voltage reading |
| `current` | Ampere (A) | Simulated current reading |
| `temperature` | Degree Celsius (°C) | Simulated temperature reading |

**Important:** The supplied data dictionary calls `value` and `threshold` fictional practice values and does not specify physical units. The units above are project assumptions made to define the interface. They must not be interpreted as verified measurements.

## 3. Input data contract

Each input record contains the following six fields. Field names are preserved exactly as supplied.

| Field | Expected type / format | Description | Rule |
|---|---|---|---|
| `sample_id` | String | Synthetic sample identifier | Required; preserve as text |
| `timestamp` | ISO 8601 date-time string | Time of sample | Required; supplied examples use UTC `Z` |
| `sensor` | String | Virtual sensor type | Required; must be `voltage`, `current`, or `temperature` |
| `value` | Numeric | Sensor reading | Required; must be a finite number |
| `threshold` | Numeric | Comparison limit | Required; must be a finite number |
| `status` | String | Record workflow status | Required; must be `open`, `pending`, or `closed` |

## 4. Interface format

The input format is CSV with one header row and one record per row.

Example (synthetic):

```csv
sample_id,timestamp,sensor,value,threshold,status
SAMPLE-DEMO-001,2026-01-01T08:00:00Z,voltage,42,60,open
```

The interface uses the same six field names as the supplied practice data. The example above is illustrative and is not an additional supplied record.

## 5. Validation rules

1. All six fields must be present.
2. `sample_id` must not be empty and must be treated as text.
3. `timestamp` must be a valid ISO 8601 date-time.
4. `sensor` must match one of the three supported sensor names exactly.
5. `value` and `threshold` must be finite numeric values.
6. `status` must be one of `open`, `pending`, or `closed`.
7. Missing values must be reported as missing; they must not be silently replaced.
8. The original input file must remain unchanged. Validation and processing must use a separate working copy.

## 6. Threshold interpretation

For demonstration, the system may calculate a separate Boolean result:

- `threshold_exceeded = true` when `value > threshold`.
- `threshold_exceeded = false` when `value <= threshold`.

This is a documented project assumption for a high-limit comparison. It does not change the supplied `status` field and does not claim to be a real equipment alarm rule.

## 7. Assumptions and decisions

- The project is simulated; no physical sensors or live hardware are connected.
- The three sensor names are taken from the supplied practice data.
- Units (V, A, °C) are assumed for documentation because the supplied data dictionary does not define them.
- The supplied status values are treated as workflow states, not sensor health or alarm states.
- Threshold comparison is an additional demonstration rule, not a rule specified by the source files.
- The supplied practice data is synthetic and is retained as the original input.
- No credentials, personal data, external accounts, or production systems are used.

## 8. Tools and workflow

- CSV files: input and validation records.
- Python: planned local validation and processing.
- Markdown: interface specification and README documentation.
- Screenshots or test logs: evidence of validation.

Workflow: preserve original input → create working copy → validate records → record expected and observed results → save output and evidence.

## 9. Limitations

- The readings are fictional practice values, not real sensor measurements.
- Units are assumptions and have not been calibrated or verified.
- The project does not connect to hardware, collect live data, or provide safety-critical alarms.
- The threshold rule is a simple high-limit comparison and may not suit every sensor or application.
