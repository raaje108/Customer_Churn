![Customer churn prediction](project-cover.svg)

# Customer churn prediction

Estimate churn probability from a customer record. A Node.js server keeps a Python worker running so the Keras model and preprocessing artifacts load once.

[Training notebook](main.ipynb) · [Prediction worker](python_service/worker.py) · [HTTP endpoints](server.js)

```mermaid
flowchart LR
    A[Browser form] --> B[Express] --> C[Python worker] --> D[Churn estimate]
```

## Run locally

Use Python 3.11 and Node.js with npm. Activate a virtual environment before running these commands from the project root. Only load model and pickle artifacts from a source you trust.

```sh
python -m pip install -r python_service/requirements.txt
npm ci
npm start
```

Open http://localhost:3000 and try a synthetic record. Check `/api/health` if the worker is still loading.

## Reading a result

The worker applies the saved feature order and scaler, then returns a probability, a binary flag and a risk band. The flag turns on above 0.5. The medium band starts at 0.4 and the high band at 0.7. A medium score can therefore fall on either side of the binary threshold.

These thresholds describe model output. Validate calibration and performance on representative held-out data before using the scores to guide decisions.

---

[More projects by Keshav Bhardwaj](https://raaje108.github.io/raaje108/)
