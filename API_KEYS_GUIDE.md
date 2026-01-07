# API Keys Setup Guide

This document provides detailed instructions for obtaining and configuring the API keys required for this project.

## Overview

This project requires two free API keys:
1. **NASA FIRMS API Key** - For VIIRS active fire hotspot data
2. **Copernicus CDS API Key** - For ERA5 weather reanalysis data

Both are completely free and registration takes less than 5 minutes total.

---

## 1. NASA FIRMS API Key

### What is it?
The Fire Information for Resource Management System (FIRMS) distributes Near Real-Time (NRT) active fire data from NASA satellites.

### How to Get It (2 minutes)

1. **Visit the API page:**
   ```
   https://firms.modaps.eosdis.nasa.gov/api/
   ```

2. **Click the "Get a MAP_KEY" button**

3. **Fill out the registration form:**
   - Name
   - Email address
   - Organization (can be "Personal" or "Student")
   - Country

4. **Check your email:**
   - You'll receive your API key immediately
   - Subject: "Your NASA FIRMS MAP_KEY"
   - The key looks like: `abc123def456ghi789jkl012mno345pq`

5. **Add to `.env` file:**
   ```env
   FIRMS_API_KEY=abc123def456ghi789jkl012mno345pq
   ```

### Usage Limits
- **Free tier:** Unlimited requests
- **Data availability:** Last 365 days for NRT data
- **No credit card required**

---

## 2. Copernicus CDS API Key

### What is it?
The Climate Data Store (CDS) provides access to ERA5 reanalysis data - the world's most comprehensive climate reanalysis dataset.

### How to Get It (3 minutes)

1. **Visit the CDS website:**
   ```
   https://cds.climate.copernicus.eu/
   ```

2. **Register for a free account:**
   - Click "Register" (top right)
   - Fill out the form with your details
   - Verify your email address

3. **Login and access your profile:**
   ```
   https://cds.climate.copernicus.eu/user
   ```

4. **Find your credentials:**
   - Scroll down to the "API key" section
   - You'll see two values:
     - **UID:** A number (e.g., `12345`)
     - **API Key:** A long string (e.g., `abcdef12-3456-7890-abcd-ef1234567890`)

5. **Format for `.env` file:**
   ```env
   CDS_API_KEY=12345:abcdef12-3456-7890-abcd-ef1234567890
   ```
   **Important:** Combine UID and API key with a colon (`:`) in between

6. **Optional - Traditional method (.cdsapirc):**
   
   Instead of using `.env`, you can create a file at:
   - **Windows:** `C:\Users\YourUsername\.cdsapirc`
   - **Linux/Mac:** `~/.cdsapirc`
   
   With this content:
   ```
   url: https://cds.climate.copernicus.eu/api
   key: 12345:abcdef12-3456-7890-abcd-ef1234567890
   ```

### Usage Limits
- **Free tier:** Generous limits for research/education
- **Data availability:** 1940-present for ERA5
- **Download limits:** ~100GB per month (more than enough for this project)

---

## Configuration File (.env)

### Step-by-Step Setup

1. **Copy the template:**
   ```bash
   cp .env.template .env
   ```

2. **Edit `.env` file:**
   Open `.env` in any text editor and replace the placeholder values:

   ```env
   # NASA FIRMS API Key
   FIRMS_API_KEY=abc123def456ghi789jkl012mno345pq

   # Copernicus CDS API
   CDS_API_URL=https://cds.climate.copernicus.eu/api
   CDS_API_KEY=12345:abcdef12-3456-7890-abcd-ef1234567890
   ```

3. **Save the file**

4. **Verify it's in .gitignore:**
   The `.env` file should never be committed to version control. Check that `.gitignore` contains:
   ```
   .env
   ```

### Windows-Specific Notes

**Using Notepad:**
```cmd
notepad .env
```

**Using VS Code:**
```cmd
code .env
```

**PowerShell:**
```powershell
# Set environment variables for current session (alternative)
$env:FIRMS_API_KEY="abc123def456ghi789jkl012mno345pq"
$env:CDS_API_KEY="12345:abcdef12-3456-7890-abcd-ef1234567890"
```

---

## Testing Your Setup

### Test 1: Verify .env file is loaded

Run in Python:
```python
from dotenv import load_dotenv
import os

load_dotenv()
print("FIRMS API Key:", os.getenv('FIRMS_API_KEY'))
print("CDS API Key:", os.getenv('CDS_API_KEY'))
```

Expected output:
```
FIRMS API Key: abc123def456ghi789jkl012mno345pq
CDS API Key: 12345:abcdef12-3456-7890-abcd-ef1234567890
```

### Test 2: Test FIRMS API

```python
import requests
api_key = os.getenv('FIRMS_API_KEY')
url = f'https://firms.modaps.eosdis.nasa.gov/api/area/csv/{api_key}/VIIRS_SNPP_NRT/0,0,1,1/1/2024-01-01'
response = requests.get(url)
print(f"Status: {response.status_code}")  # Should be 200
```

### Test 3: Test CDS API

```python
import cdsapi
c = cdsapi.Client(
    url=os.getenv('CDS_API_URL'),
    key=os.getenv('CDS_API_KEY')
)
# If no error, configuration is correct
print("CDS API configured successfully!")
```

---

## Troubleshooting

### FIRMS API Issues

**Error: "Invalid API key"**
- Check for extra spaces or quotes in `.env`
- Ensure the key is a single line without line breaks
- Verify the key from your email

**Error: "No data available"**
- The API might be temporarily down
- Check data availability at: https://firms.modaps.eosdis.nasa.gov/

### CDS API Issues

**Error: "Invalid API key"**
- Verify the format is `UID:APIkey` with a colon
- Check both values from your CDS profile page
- Ensure no extra spaces before/after the colon

**Error: "Service agreement not accepted"**
- Login to CDS website
- Navigate to any dataset page
- Accept the terms of service
- Try again

**Error: "Connection timeout"**
- CDS servers can be slow during peak hours
- Try again later or during off-peak times (evening/night in Europe)

### .env File Not Loading

**Check file location:**
```python
import os
print("Current directory:", os.getcwd())
print(".env exists:", os.path.exists('.env'))
```

The `.env` file must be in the same directory as your notebook.

**Check file encoding:**
- Save as UTF-8 (not UTF-8 with BOM)
- Use Unix line endings (LF) if possible

---

## Running Without API Keys (Demo Mode)

The notebook is designed to work without API keys by generating synthetic data:

1. Leave `.env` empty or don't create it
2. The notebook will automatically:
   - Generate synthetic VIIRS hotspot data
   - Generate synthetic ERA5 weather data
   - Print warnings about using demo data

This is perfect for:
- Testing the pipeline
- Learning how the code works
- Classroom demonstrations

**Note:** Synthetic data is random and won't produce meaningful real-world predictions. Use real API keys for actual fire risk analysis.

---

## Security Best Practices

✅ **DO:**
- Store API keys in `.env` file
- Add `.env` to `.gitignore`
- Share `.env.template` (without keys)
- Regenerate keys if accidentally committed

❌ **DON'T:**
- Commit `.env` to version control
- Share API keys in screenshots
- Hardcode keys in notebooks
- Post keys in issue trackers or forums

---

## Additional Resources

### NASA FIRMS
- Website: https://firms.modaps.eosdis.nasa.gov/
- API Documentation: https://firms.modaps.eosdis.nasa.gov/api/
- Data Guide: https://www.earthdata.nasa.gov/learn/find-data/near-real-time/firms

### Copernicus CDS
- Website: https://cds.climate.copernicus.eu/
- Documentation: https://cds.climate.copernicus.eu/api-how-to
- ERA5 Guide: https://confluence.ecmwf.int/display/CKB/ERA5

### Python-dotenv
- Documentation: https://pypi.org/project/python-dotenv/

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│ QUICK SETUP CHECKLIST                                       │
├─────────────────────────────────────────────────────────────┤
│ ☐ Register at firms.modaps.eosdis.nasa.gov/api             │
│ ☐ Get FIRMS API key from email                             │
│ ☐ Register at cds.climate.copernicus.eu                    │
│ ☐ Get CDS UID and API key from profile page                │
│ ☐ Copy .env.template to .env                               │
│ ☐ Add FIRMS_API_KEY=your_key                               │
│ ☐ Add CDS_API_KEY=uid:apikey                               │
│ ☐ Verify .env is in .gitignore                             │
│ ☐ Test by running first few notebook cells                 │
└─────────────────────────────────────────────────────────────┘
```

---

**Need Help?** Check the troubleshooting section or run the notebook in demo mode (without API keys) to test the pipeline first.
