
# Clinic Appointments Data Cleaning

A Python data cleaning and audit-ready documentation workflow for a clinic appointments dataset, producing a standardized dataset (`cleaned_clinic_appointments.csv`) and a step-by-step summary.

## Tools & Libraries
- Python (`pandas`, `numpy`)
- Google Colab

## Key Cleaning & Verification Steps
- **Duplicates:** Checked full duplicate rows (`0` duplicates found and removed).
- **Billing Amount (`billing_amount`):** Removed text/symbols, converted to numeric (`float64`), imputed `50` missing values with the median, and verified `0` outliers via IQR.
- **Dates (`appointment_date`, `booking_date`):** Handled mixed formats and day/month order differences, then converted columns from `object` to `datetime64[ns]`.
- **Gender (`gender`):** Standardized labels to `Male`/`Female`, mapped `0`/`1` to `Invalid_Code`, and replaced nulls with `Unknown`.
- **Follow-up_required (`follow_up_required`):** Standardized values to `Yes` and `No`.
- **Text & Outliers:** Trimmed whitespace (`doctor`, `department`) and verified `0` IQR outliers for `age` and `billing_amount`.

## Before vs. After Summary

| Aspect | Before Cleaning | After Cleaning |
| :--- | :--- | :--- |
| **Duplicate Rows** | Unchecked raw rows | `0` duplicates verified |
| **Dates (`appointment_date`, `booking_date`)** | Mixed formats & `object` type | Standardized & converted to `datetime64[ns]` |
| **Billing Amount (`billing_amount`)** | Text/symbols, mixed types & `50` missing values | Numeric (`float64`), `50` missing values imputed with median, `0` IQR outliers |
| **Gender (`gender`)** | Inconsistent labels, `0`/`1` codes & nulls | Standardized to `Male`/`Female`, `Invalid_Code`, and `Unknown` |
| **Follow-up (`follow_up_required`)** | Unstandardized values | Standardized to `Yes` and `No` |
| **Text Fields (`doctor`, `department`)** | Leading/trailing whitespace | Trimmed and clean |
| **Outliers (`age`, `billing_amount`)** | Unverified | `0` outliers via IQR |

## Output
- `cleaned_clinic_appointments.csv`
- 
