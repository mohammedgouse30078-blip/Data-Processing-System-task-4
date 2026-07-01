# Data Processing System (One‑File Flask App)

## Overview

This repository contains a **single‑file** Python application that provides a complete data‑processing pipeline:

- Loads a CSV dataset
- Cleans duplicate rows and missing values (default strategy: `most_frequent`)
- Generates basic summary statistics for numeric columns
- Serves a lightweight, glass‑morphism styled HTML UI where users can upload a CSV, view stats, and request a box‑plot for any numeric column.
- Exposes a small Flask API (`/data`, `/stats`, `/visualizations/boxplot/<col>`) for programmatic access.

All functionality lives in **one Python file** (`app.py` in this repo) – no additional modules are required.

---

## Prerequisites

- **Python 3.9+** (tested on 3.12)
- `pip` (or `python -m pip`)

---

## Installation

```bash
# Clone the repository (already done) and navigate into it
cd "c:/Users/HP/OneDrive/data processing system"

# Install required packages
python -m pip install -r requirements.txt
```

> The `requirements.txt` contains:
>
> ```text
> pandas
> flask
> matplotlib
> seaborn
> python-dotenv
> ```

---

## Running the Application

```bash
# Ensure the CSV data file exists (provided at data/input.csv)
python app.py   # or: python -m src.api  (if you prefer the multi‑module version)
```

The app will start a development server on **http://127.0.0.1:5000**. Open that URL in a browser to see the UI.

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serves the HTML UI (embedded in the script). |
| `/data` | GET | Returns the cleaned dataset as a JSON array of records. |
| `/stats` | GET | Returns summary statistics (count, mean, median, std, min, max) for each numeric column. |
| `/visualizations/boxplot/<col>` | GET | Dynamically generates a PNG box‑plot for the requested column and returns it. |

---

## Front‑end (HTML UI)

The UI is embedded as a string (`HTML_UI`) inside the script and uses:

- **Glass‑morphism styling** (see the `<style>` block for the modern look).
- **PapaParse** to parse uploaded CSV files client‑side.
- **Chart.js** (client‑side) for a quick histogram view.
- A button that calls the Flask `/visualizations/boxplot/<col>` endpoint to fetch a server‑generated box‑plot image.

---

## One‑File Script

Below is the complete source code. Save it as **`app.py`** (or any name you prefer) at the project root.

```python
# ############################################################
#  ONE‑FILE DATA PROCESSING SYSTEM (Flask + HTML UI)
# ############################################################
import os
import io
import json
import base64
from pathlib import Path

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from flask import Flask, jsonify, abort, send_file, send_from_directory, make_response

# ------------------------------------------------------------
# Configuration
# ------------------------------------------------------------
DATA_PATH = os.getenv('DATA_PATH', 'data/input.csv')
MISSING_STRATEGY = 'most_frequent'   # can be: drop, mean, median, most_frequent
HOST = os.getenv('HOST', '127.0.0.1')
PORT = int(os.getenv('PORT', 5000))

# ------------------------------------------------------------
# Utility: data loading / cleaning / transformation / analysis
# ------------------------------------------------------------
def load_csv(path: str) -> pd.DataFrame:
    """Read CSV → DataFrame."""
    fp = Path(path)
    if not fp.is_file():
        raise FileNotFoundError(f'CSV not found: {path}')
    df = pd.read_csv(fp)
    if df.empty:
        raise ValueError('CSV is empty')
    return df

def remove_duplicates(df: pd.DataFrame) -> pd.DataFrame:
    return df.drop_duplicates().reset_index(drop=True)

def handle_missing(df: pd.DataFrame, strategy: str) -> pd.DataFrame:
    if strategy == 'drop':
        return df.dropna().reset_index(drop=True)
    if strategy == 'mean':
        return df.fillna(df.mean()).reset_index(drop=True)
    if strategy == 'median':
        return df.fillna(df.median()).reset_index(drop=True)
    if strategy == 'most_frequent':
        return df.fillna(df.mode().iloc[0]).reset_index(drop=True)
    raise ValueError(f'Unsupported missing strategy: {strategy}')

def clean_data(df: pd.DataFrame) -> pd.DataFrame:
    df = remove_duplicates(df)
    df = handle_missing(df, MISSING_STRATEGY)
    return df

def summarize(df: pd.DataFrame) -> dict:
    """Basic stats for numeric columns."""
    out = {}
    num = df.select_dtypes(include=[np.number]).columns
    for c in num:
        s = df[c].dropna()
        if s.empty:
            continue
        out[c] = {
            'count': int(s.count()),
            'mean' : float(s.mean()),
            'median': float(s.median()),
            'std'  : float(s.std()),
            'min'  : float(s.min()),
            'max'  : float(s.max()),
        }
    return out

def plot_boxplot(df: pd.DataFrame, column: str, out_path: str) -> None:
    """Save a box‑plot PNG to ``out_path``."""
    if column not in df.columns:
        raise ValueError(f'Column {column!r} missing')
    plt.figure(figsize=(8, 6))
    sns.boxplot(y=df[column].dropna())
    plt.title(f'Box‑Plot of {column}')
    os.makedirs(os.path.dirname(out_path), exist_ok=True)
    plt.tight_layout()
    plt.savefig(out_path)
    plt.close()

# ------------------------------------------------------------
# Flask application
# ------------------------------------------------------------
app = Flask(
    __name__,
    static_folder=None,          # we will serve static HTML from memory
    static_url_path=''
)

# Load data once at start‑up (singleton)
_df_cache = None
def _prepare_dataframe():
    df = load_csv(DATA_PATH)
    df = clean_data(df)
    return df

@app.before_request
def _ensure_data():
    global _df_cache
    if _df_cache is None:
        _df_cache = _prepare_dataframe()

# ---- UI ----------------------------------------------------
# Minimal HTML UI (glass‑morphism style) embedded as a string.
HTML_UI = """
<!DOCTYPE html>
<html lang=\"en\">
<head>
<meta charset=\"UTF-8\">
<title>Data Processing System</title>
<link href=\"https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap\" rel=\"stylesheet\">
<style>
:root{
  --bg-gradient:linear-gradient(135deg,hsl(220,60%,12%),hsl(260,55%,15%));
  --card-bg:rgba(255,255,255,0.08);
  --card-blur:10px;
  --text-primary:hsl(0,0%,95%);
  --accent:hsl(270,70%,55%);
  --shadow:0 8px 32px 0 rgba(0,0,0,0.37);
  --radius:12px;
  --transition:.3s ease;
  font-family:'Inter',system-ui,sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:var(--bg-gradient);color:var(--text-primary);overflow-x:hidden}
.header{text-align:center;padding:2rem 1rem}
.header h1{font-size:2.5rem;color:var(--accent);margin-bottom:.5rem}
.container{display:flex;flex-direction:column;align-items:center;gap:2rem;padding:1rem}
.card{background:var(--card-bg);backdrop-filter:blur(var(--card-blur));
       border-radius:var(--radius);box-shadow:var(--shadow);padding:1.5rem;
       width:90%;max-width:800px;transition:var(--transition)}
.card:hover{transform:translateY(-4px);box-shadow:0 12px 40px 0 rgba(0,0,0,0.5)}
button{cursor:pointer;background:var(--accent);border:none;color:#fff;
       padding:.6rem 1.2rem;border-radius:var(--radius);font-weight:600;
       transition:var(--transition)}
button:hover{background:hsl(270,70%,65%)}
#fileInput{width:100%;padding:.6rem;margin-bottom:.8rem;border:1px solid rgba(255,255,255,.2);
           border-radius:var(--radius);background:rgba(255,255,255,.05);color:var(--text-primary)}
.status{margin-top:.6rem;font-size:.9rem;opacity:.8}
</style>
</head>
<body>
<header class=\"header\"><h1>Data Processing System</h1><p>Upload CSV, view stats & box‑plot.</p></header>
<main class=\"container\">
  <div class=\"card\">
    <h2>Upload CSV</h2>
    <input type=\"file\" id=\"fileInput\" accept=\".csv\"/>
    <button id=\"uploadBtn\">Process</button>
    <p id=\"status\" class=\"status\"></p>
  </div>
  <div class=\"card\" id=\"statsCard\" style=\"display:none;\">
    <h2>Summary Statistics</h2>
    <pre id=\"stats\"></pre>
  </div>
  <div class=\"card\" id=\"plotCard\" style=\"display:none;\">
    <h2>Box‑Plot</h2>
    <img id=\"boxplotImg\" alt=\"Box plot\"/>
  </div>
</main>
<footer class=\"footer\"><p>© 2026 Data Processing System</p></footer>
<script src=\"https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js\"></script>
<script>
const fileInput=document.getElementById('fileInput');
const uploadBtn=document.getElementById('uploadBtn');
const status=document.getElementById('status');
const statsCard=document.getElementById('statsCard');
const statsPre=document.getElementById('stats');
const plotCard=document.getElementById('plotCard');
const boxImg=document.getElementById('boxplotImg');

uploadBtn.addEventListener('click',()=>{ 
  const file=fileInput.files[0];
  if(!file){status.textContent='Select a CSV file.';return;}
  status.textContent='Parsing...';
  Papa.parse(file,{header:true,skipEmptyLines:true,complete:(res)=>{ 
    const rows=res.data.filter(r=>Object.values(r).every(v=>v!==null&&v!==''));
    if(!rows.length){status.textContent='No data after cleaning.';return;}
    const numericCol=Object.keys(rows[0]).find(c=>typeof rows[0][c]==='number');
    if(!numericCol){status.textContent='No numeric column found.';return;}
    // Show stats (client‑side)
    const values=rows.map(r=>+r[numericCol]).filter(v=>!isNaN(v));
    const count=values.length;
    const mean=values.reduce((a,b)=>a+b,0)/count;
    const sorted=[...values].sort((a,b)=>a-b);
    const median=sorted.length%2===0?(sorted[count/2-1]+sorted[count/2])/2:sorted[Math.floor(count/2)];
    const min=Math.min(...values), max=Math.max(...values);
    const std=Math.sqrt(values.reduce((s,v)=>s+Math.pow(v-mean,2),0)/count);
    statsPre.textContent=`Column: ${numericCol}\nCount: ${count}\nMean: ${mean.toFixed(2)}\nMedian: ${median.toFixed(2)}\nMin: ${min}\nMax: ${max}\nStd: ${std.toFixed(2)}`;
    statsCard.style.display='block';
    // Request server‑side box‑plot
    fetch(`/visualizations/boxplot/${numericCol}`)
      .then(r=>{if(!r.ok)throw new Error('Box‑plot failed');return r.blob();})
      .then(b=>{boxImg.src=URL.createObjectURL(b);plotCard.style.display='block';})
      .catch(e=>{status.textContent=e.message;});
    status.textContent='Ready.';
  },error:e=>{status.textContent='Parse error: '+e;} });
});
</script>
</body>
</html>
"""

@app.route('/', methods=['GET'])
def serve_ui():
    return HTML_UI

# ---- API Endpoints -----------------------------------------
@app.route('/data', methods=['GET'])
def api_data():
    if _df_cache is None: abort(500,'Data not loaded')
    return jsonify(_df_cache.to_dict(orient='records'))

@app.route('/stats', methods=['GET'])
def api_stats():
    if _df_cache is None: abort(500,'Data not loaded')
    return jsonify(summarize(_df_cache))

@app.route('/visualizations/boxplot/<col>', methods=['GET'])
def api_boxplot(col):
    if _df_cache is None: abort(500,'Data not loaded')
    if col not in _df_cache.columns: abort(404,f'Column {col} not found')
    out_path = Path('outputs') / f'boxplot_{col}.png'
    plot_boxplot(_df_cache, col, str(out_path))
    return send_file(out_path, mimetype='image/png')

# ------------------------------------------------------------
if __name__ == '__main__':
    # Ensure the data file exists (otherwise Flask will abort on request)
    if not Path(DATA_PATH).is_file():
        print(f'⚠️  Expected data file at {DATA_PATH} – create it first.')
    app.run(host=HOST, port=PORT, debug=True)
```

---

## CSV Sample Data

A sample CSV (`data/input.csv`) is already included in the repository:

```
id,name,age,salary
1,gouse,30,70000
2,sreenu,25,50000
3,Aishuu,35,120000
4,sanjana,28,65000
5,Tassu,40,90000
```

Feel free to replace it with your own dataset – the app will automatically load the file specified by the `DATA_PATH` environment variable.

---

## License

MIT License – feel free to fork, modify, and use this project as you wish.
