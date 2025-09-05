### Overview
This project is a simple `Flask` API for crop yield prediction using a pre-trained machine learning model. The model (`dtr.pkl`) and preprocessing pipeline (`preprocessor.pkl`) are loaded on server start. Incoming inputs are transformed and passed to the model to return a prediction.

- **Entry file**: `app.py`
- **Endpoint**: `GET/POST /api`
- **Inputs**: `Year`, `average_rain_fall_mm_per_year`, `pesticides_tonnes`, `avg_temp`, `Area`, `Item`
- **Output**: Predicted crop yield (returned as a list containing one value)

### Requirements
From `requirements.txt`:

```
Gunicorn
Flask==3.0.2
Flask-Cors==4.0.0
numpy==1.26.4
pandas==2.2.1
scikit-learn==1.2.2
```

Model artifacts expected at the project root:

- `dtr.pkl` (trained model)
- `preprocessor.pkl` (feature preprocessor)

An optional dataset file is present: `yield_df.csv` (potentially used during development/training).

Note: It is recommended to create a fresh virtual environment instead of using the checked-in `myvirtualenvironment` folder.

### Setup and Run (Locally)
1) Create and activate a virtual environment (Windows PowerShell example):
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2) Install dependencies:
```powershell
pip install -r requirements.txt
```

3) Run the server during development:
```powershell
set FLASK_APP=app.py
flask run --host=0.0.0.0 --port=5000
```

Or run directly with Python:
```powershell
python app.py
```

If you prefer Gunicorn (typically on Linux/Windows via WSL):
```bash
gunicorn -w 2 -b 0.0.0.0:5000 app:app
```

The server will be available at: `http://localhost:5000`

### API Usage
Endpoint: `/api`

- Current flow is two-step:
  - Send a **POST** to compute and store the latest prediction internally (empty response body).
  - Call **GET** to retrieve the last computed prediction from a global variable.

This means the returned prediction will always reflect the latest POST request sent to the server.

#### 1) POST /api
Request body (JSON):
```json
{
  "Year": 2013,
  "average_rain_fall_mm_per_year": 1200.5,
  "pesticides_tonnes": 35.7,
  "avg_temp": 22.4,
  "Area": "Egypt",
  "Item": "Wheat"
}
```

Example with curl:
```bash
curl -X POST http://localhost:5000/api \
  -H "Content-Type: application/json" \
  -d '{
        "Year": 2013,
        "average_rain_fall_mm_per_year": 1200.5,
        "pesticides_tonnes": 35.7,
        "avg_temp": 22.4,
        "Area": "Egypt",
        "Item": "Wheat"
      }'
```

The response body will be empty (`""`), but the prediction is stored internally.

#### 2) GET /api
Returns the last prediction computed via POST:
```json
{
  "prediction": [[123.456]]
}
```

Important notes about current behavior:
- You must send POST before GET to obtain a prediction.
- The value is wrapped in a 2D list due to `reshape(1,-1).tolist()` used on the model output.
- If no POST has been sent since the server started, GET may return an empty/default value.

### Field Formats
- **Year**: Integer or float representing the year.
- **average_rain_fall_mm_per_year**: Float (annual rainfall in mm).
- **pesticides_tonnes**: Float (pesticides quantity in tonnes).
- **avg_temp**: Float (average temperature).
- **Area**: String representing the country/region (categorical, encoded by `preprocessor`).
- **Item**: String representing the crop type (categorical, encoded by `preprocessor`).

### Project Structure
```
crop_yield_prediction_api-master/
├─ app.py
├─ dtr.pkl
├─ preprocessor.pkl
├─ requirements.txt
├─ yield_df.csv
└─ myvirtualenvironment/   # recommended to ignore and use a fresh venv
```

### CORS
CORS is enabled for all routes under `/api` using `Flask-Cors`:
```python
from flask_cors import CORS
CORS(app, resources={r"/api/*": {"origins": "*"}})
```
This allows web clients from different origins to call the API.

### Suggested Improvements
- Make `POST /api` return the prediction directly instead of relying on a global.
- Add input validation and clear error messages for missing/invalid fields.
- Document allowed categorical values for `Area` and `Item` (from training data).
- Add unit and integration tests.

### License
No license file is included. Add a `LICENSE` file if you want to define usage terms.


