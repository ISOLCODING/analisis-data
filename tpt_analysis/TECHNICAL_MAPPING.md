# Technical Documentation: BPS API to DataFrame Mapping Logic

## Overview
This document explains the technical logic used to transform raw JSON responses from the BPS Web API into a structured Pandas DataFrame for analysis.

## 1. API Response Structure
The BPS API (Format: `list/model/data`) returns a key-value pair structure in the `datacontent` field. The keys are concatenated strings representing multiple dimensions.

### Key Format
The key is a 13-14 digit string composed of:
`{RegionID}{VarID}{TurVar}{YearID}{TurTahunID}`

**Example Key:** `31005430123189`

| Segment | Length | Value | Meaning |
| :--- | :--- | :--- | :--- |
| **Region** | 4 digits | `3100` | **DKI Jakarta** (Provincial Code) |
| **Variable** | 3 digits | `543` | **TPT** (Variable Code) |
| **TurVar** | 1 digit | `0` | No derivative variable (Main value) |
| **Year** | 3 digits | `123` | **2023** (Internal Year Code) |
| **Period** | 3 digits | `189` | **Februari** (Time Period Code) |

## 2. Transformation Algorithm
The transformation process involves iterating through these keys and applying lookup maps.

### Step-by-Step Logic
1.  **Fetch Data**: Retrieve JSON for each year (e.g., Code `123`, `124`, `125`).
2.  **Iterate `datacontent`**: Loop through every key-value pair in the response.
3.  **Parse Key**: Slicing the string key:
    *   `region_id = key[:4]`
    *   `turtahun_id = key[-3:]`
4.  **Filter**: Keep only if `region_id` matches target (DKI: `3100`, Jabar: `3200`).
5.  **Map Values**:
    *   `region_id` → Region Name (e.g., "DKI Jakarta")
    *   `year_code` → Year (e.g., 2023)
    *   `turtahun_id` → Period Label (Looked up from metadata, e.g., "Februari", "Agustus")
6.  **Construct DataFrame**: Append to list and convert to Pandas DataFrame.

## 3. Python Implementation Snippet
```python
def transform_bps_response_to_df(data_list, years_map):
    rows = []
    for year_code, data in data_list.items():
        content = data.get("datacontent", {})
        turtahun_map = {item['val']: item['label'] for item in data.get('turtahun', [])}
        
        for full_key, value in content.items():
            region_id = full_key[:4]
            if region_id in REGIONS_FILTER:
                turtahun_id = int(full_key[-3:])
                period_label = turtahun_map.get(turtahun_id, f"Code_{turtahun_id}")
                
                rows.append({
                    "Year": years_map[year_code],
                    "Region": REGIONS_FILTER[region_id],
                    "Period": period_label,
                    "Value": float(value)
                })
    return pd.DataFrame(rows)
```

## 4. Final Data Structure
The resulting DataFrame (`clean_bps_data_final.csv`) has the following columns:
*   `Year`: Integer (2023, 2024, 2025)
*   `Region Code`: String (3100, 3200)
*   `Region Name`: String (DKI Jakarta, Jawa Barat)
*   `Period`: String (Februari, Agustus)
*   `TPT (%)`: Float (Unemployment Rate)
