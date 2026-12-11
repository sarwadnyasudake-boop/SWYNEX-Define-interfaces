# ⚡ SIMULATED SENSOR MONITOR
### Virtual Sensor Interface | Embedded Systems | Data Validation

<p align="center">
  <img src="https://img.shields.io/badge/Project-Sensor%20Monitor-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Embedded%20Systems-00A86B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Data-Synthetic-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

<p align="center">
  <b>A structured virtual sensor interface designed to organize, process, and validate simulated sensor data.</b>
</p>

---

## 🔍 01. Project Overview

The **Simulated Sensor Monitor** project focuses on defining a standardized virtual sensor interface for a sensor-monitoring application.

It uses a synthetic dataset containing voltage, current, and temperature readings. The project documents the data structure, defines assumed measurement units, processes sensor records, and performs validation tests to check input quality.

The goal is to demonstrate how structured sensor data can be documented and validated before being used in an embedded monitoring system.

## 🎯 02. Project Objectives

- Define a standardized virtual sensor interface.
- Identify sensor parameters, data types, and measurement units.
- Organize and process simulated sensor readings.
- Implement a threshold comparison flag.
- Validate normal, missing-field, and unsupported-sensor inputs.
- Maintain separate original and processed datasets.

## 🛠️ 03. Technology Stack

| Technology | Purpose |
|---|---|
| 📄 CSV | Sensor data storage |
| 📝 Markdown | Interface documentation |
| 🐙 GitHub | Version control and project hosting |
| 🔧 JSON | Sample input structure |
| ✅ Data validation | Input verification |

## 📡 04. Sensor Interface Specification

The interface uses six primary data fields:

| Parameter | Description |
|---|---|
| `sample_id` | Unique sample identifier |
| `timestamp` | Date and time of measurement |
| `sensor` | Sensor category |
| `value` | Recorded sensor value |
| `threshold` | Reference threshold |
| `status` | Record status |

### Supported sensor categories

| Sensor | Assumed Unit |
|---|---|
| Voltage | Volt (V) |
| Current | Ampere (A) |
| Temperature | Celsius (°C) |

**Note:** These units are documented assumptions because the supplied data dictionary does not specify physical units.

## ⚙️ 05. Data Processing Logic

The processed dataset preserves the six original fields and introduces an additional calculated field:

`threshold_exceeded`

**Logic:**

```text
IF value > threshold
    threshold_exceeded = TRUE
ELSE
    threshold_exceeded = FALSE
```

This provides a simple way to identify readings above their configured threshold without modifying the original status field.

### Processing summary

- Input records: 24
- Processed records: 24
- Additional field: `threshold_exceeded`
- Records above threshold: 13

## 🧪 06. Validation & Testing

Three validation scenarios were documented and tested.

| Test ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| T01 | Normal input | Accept record | ✅ PASS |
| T02 | Missing required value | Reject record | ✅ PASS |
| T03 | Unsupported sensor | Reject record | ✅ PASS |

**Validation outcome:** 3 out of 3 test cases passed.

Detailed results are available in `validation-results.csv` and `validation-evidence.txt`.

## 📂 07. Repository Structure

```text
SWYNEX-Define-interfaces/
│
├── README.md
├── interface-spec.md
├── practice-data.csv
├── processed-sensor-data.csv
├── validation-results.csv
└── validation-evidence.txt
```

## 🔐 08. Data Integrity & Assumptions

- The project uses synthetic practice data.
- Original input and processed output are maintained separately.
- Sensor measurement units are documented assumptions.
- Threshold evaluation uses a simple greater-than comparison.
- The project is a simulated demonstration, not a physical sensor deployment.
- It is not intended for safety-critical applications.

## 🚀 09. Project Outcome

This project demonstrates the foundational workflow of an embedded sensor-data interface:

**Define → Structure → Process → Validate → Document**

It establishes a clear foundation for future sensor-monitoring and IoT applications.

## 👨‍💻 10. Project Information

**Project:** Simulated Sensor Monitor  
**Internship:** SWYNEX Embedded Systems Internship  
**Assignment:** Task 1 – Define Interfaces  
**Project Type:** Simulated / Documentation / Data Validation

---

<p align="center">
  <b>⚡ Building strong foundations in Embedded Systems, one project at a time.</b>
</p>

<p align="center">
  ⭐ If you find this project interesting, feel free to explore the repository!
</p>
