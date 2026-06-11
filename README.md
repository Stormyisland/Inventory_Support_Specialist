# Inventory_Support_Specialist
Inventory Support Specialist for logistics

# Inventory Support Specialist – Job Profile JSON

## What this is

A JSON file containing the complete job description for an **Inventory Support Specialist** role, including responsibilities, qualifications, salary range, and KPIs.

## Files

- `inventory_support_specialist.json` – The job profile data

## How to use

### 1. View or edit the file
Open the JSON in any text editor (Notepad, VS Code, etc.) to adjust:
- Salary range
- Job responsibilities
- Required skills
- Location details

### 2. Import into an ATS
Most applicant tracking systems (Greenhouse, Lever, BambooHR) accept JSON or CSV. If your ATS requires CSV:
- Use a free online JSON-to-CSV converter
- Or use this Python script:
```python
import json, csv
with open('inventory_support_specialist.json') as f:
    data = json.load(f)
# Flatten and save as CSV manually or with pandas
