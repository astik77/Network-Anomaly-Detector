# Network Anomaly Detector

A lightweight, machine-learning-based Intrusion Detection System (IDS) in Python that uses **unsupervised learning (`IsolationForest`)** to detect anomalous network traffic from NSL-KDD-formatted connection logs and export flagged records to CSV.

Instead of relying on predefined attack signatures, the model learns statistical patterns from numeric connection features and isolates outliers as potential threats.

---

## Project Structure

```text
Network-Anomaly-Detector/
├── analyzer.py      # Trains the Isolation Forest model on traffic.txt and saves ai_brain.pkl
├── scanner.py       # Loads ai_brain.pkl, scans a target traffic file, and exports anomalies
├── traffic.txt      # Sample NSL-KDD dataset (22,544 records, 43 columns)
├── ai_brain.pkl     # Pre-trained Isolation Forest model (39 numeric features)
└── README.md
```

---

## How It Works

The project is split into two stages:

1. **Model Training (`analyzer.py`)**
   - Loads `traffic.txt` using `pandas` (no header row).
   - Selects numeric columns (`select_dtypes(include=['number'])`) and fills missing values with `0`.
   - Fits a `scikit-learn` `IsolationForest(contamination=0.05, random_state=42)` model across 39 numeric features.
   - Saves the trained model to `ai_brain.pkl` using `joblib`.

2. **Traffic Scanning (`scanner.py`)**
   - Loads the serialized `ai_brain.pkl` model.
   - Reads a new traffic CSV/TXT file and applies the same numeric feature filtering and `fillna(0)` preprocessing.
   - Runs `predict()` to classify each connection (`1` = normal, `-1` = anomaly).
   - Filters all flagged anomalies (`Anomaly_Score == -1`) and writes them to `live_threats_caught.csv`.

---

## Tech Stack

- **Language:** Python 3.x
- **Machine Learning:** `scikit-learn` (`IsolationForest`)
- **Data Processing:** `pandas`
- **Model Serialization:** `joblib`

---

## Getting Started

### 1. Install Dependencies

```bash
pip install pandas scikit-learn joblib
```

### 2. Train the Model (Optional)

A pre-trained `ai_brain.pkl` is already included in the repository. To retrain it on `traffic.txt`:

```bash
python analyzer.py
```

This generates an updated `ai_brain.pkl` in the project root.

### 3. Scan a Traffic File

Open `scanner.py` and replace the placeholder on line 17 with your input file name (for example, `'traffic.txt'` or another NSL-KDD-formatted file):

```python
df = pd.read_csv('traffic.txt', header=None)
```

Then run:

```bash
python scanner.py
```

Flagged connections will be saved to `live_threats_caught.csv`.

---

## Dataset & Input Notes

- The included `traffic.txt` follows the 43-column **NSL-KDD** format (41 connection features, 1 attack label column, and 1 difficulty score column).
- Because both scripts keep all numeric columns (`39` features in `traffic.txt`) and drop string columns (protocol, service, flag, and label), any input file passed to `scanner.py` must have the **exact same 39 numeric columns** expected by `ai_brain.pkl`.
- This tool performs **offline/batch analysis** on tabular CSV/TXT connection logs rather than live packet capture.