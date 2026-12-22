## Yugandhar Naga Venkat Sai Gutti

M.Sc. student in Industrial Artificial Intelligence at Hochschule Albstadt-Sigmaringen, based in Germany. I build and evaluate AI and software systems in Python, from computer vision and sensor data to performance analysis, with tests, benchmarks and honest reporting of what the results do and do not show.

Open to internship and working student positions in AI and software engineering.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yugandhar%20Gutti-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yugandhar-naga-venkat-sai-gutti-790bb6381/)

### Featured projects

**[AutoContext: Automotive AI Context Assistant](https://github.com/yugandhargutti1409-rgb/automotive-ai-context-assistant)** · [Live demo](https://autocontext-assistant.streamlit.app)

A retrieval-augmented assistant for EV and automotive questions. It searches original explainer documents with BM25, MiniLM embeddings in FAISS, or both fused, keeps short in-memory conversations so follow-ups work, cites every answer and declines what its sources do not support.

- **Result:** on a held-out set written before tuning, hybrid retrieval did not beat BM25 (MRR 0.958 vs 0.986, difference not significant). Memory lifted answered follow-ups from 3 of 9 to 8 of 9, and no out-of-scope question was answered. The hosted demo quotes its sources; no language model writes the answers. Not diagnostic software.
- **Stack:** Python, Sentence Transformers, FAISS, FastAPI, Pydantic, Streamlit, pytest, Docker, GitHub Actions

**[FrameScope: Gaming Performance Analyzer](https://github.com/yugandhargutti1409-rgb/framescope-gaming-performance-analyzer)** · [Live demo](https://framescope-gaming.streamlit.app)

Average FPS hides the hitches players notice. FrameScope imports PresentMon frame-time CSVs, computes FPS, 1% lows and stutter events, compares runs with confidence intervals, and detects stutter with statistical and machine-learning methods.

- **Result:** with settings frozen beforehand, on 120 held-out *synthetic* sessions, a rolling median/MAD detector reached F1 0.932 against 0.694 for an Isolation Forest. No real game recordings were evaluated. CapFrameX import is provisional until checked against real exports.
- **Stack:** Python, pandas, SciPy, scikit-learn, Plotly, Streamlit, pytest, Docker, GitHub Actions

**[Industrial Visual Inspection](https://github.com/yugandhargutti1409-rgb/industrial-visual-inspection)** · [Live demo](https://industrial-visual-inspection.vercel.app/#/demo)

Healthy parts get rejected when lighting drifts. I built a PatchCore-style anomaly detector with lighting compensation and image-quality gates, served through FastAPI with a React console and an ONNX Runtime backend.

- **Result:** on held-out lighting conditions (MVTec AD screw test split), adaptive compensation cut healthy false rejections by 15 to 33 percentage points, but defect recall also fell, so the research question remains **inconclusive**. This is a research prototype, not a production system.
- **Stack:** Python, PyTorch, OpenCV, FastAPI, Pydantic, SQLite, React, TypeScript, ONNX Runtime, pytest

**[MotorLab: Multisensor Motor Fault Diagnosis](https://github.com/yugandhargutti1409-rgb/multisensor-motor-fault-diagnosis)** · [Live demo](https://motorlab-diagnosis.vercel.app)

Real sensors get noisy, clip or drop out. MotorLab diagnoses bearing faults from vibration and motor-current signals, checks sensor quality, and routes to single-sensor fallback models or a manual-inspection request when a sensor fails.

- **Result:** on bearings never seen in training (Paderborn dataset), sensor-masked fusion beat standard fusion with the same architecture: macro-F1 0.645 vs 0.585 with the current sensor missing. The gain is small relative to bearing-to-bearing variation, and the abstention policy was not shown to be better than chance.
- **Stack:** Python, PyTorch, scikit-learn, NumPy, SciPy, pandas, ONNX Runtime, pytest

**More:** [COVID-19 detection from CT images](https://github.com/yugandhargutti1409-rgb/Covid_19_detector) (code for the IEEE paper below; research code, not clinically validated) · [Sudoku solver](https://github.com/yugandhargutti1409-rgb/Sudoku_Solver) (JavaScript)

### Technical skills

| Area | Tools |
|---|---|
| Languages | Python, SQL, TypeScript, JavaScript, Java |
| Machine learning | PyTorch, TensorFlow, Keras, scikit-learn, CNNs, transfer learning, anomaly detection |
| Computer vision | OpenCV, YOLO, image preprocessing |
| Generative AI | RAG, agent workflows, LLM output evaluation, OCR |
| Data and visualisation | pandas, NumPy, SciPy, Matplotlib, Plotly, Streamlit, SQLite, MySQL |
| Software engineering | FastAPI, Pydantic, React, Django, Docker, Git, Linux |
| Testing and performance | pytest, GitHub Actions, ONNX Runtime, CPU benchmarking, frame-time analysis |

### Experience

| Role | Organisation | Period | Focus |
|---|---|---|---|
| AI Engineer Intern | Smartimpact Technologies | 12/2025 to 05/2026 | API integrations, RAG, OCR, agent workflows, answer evaluation |
| Computer Vision Intern | SPM IT Solutions | 03/2025 to 08/2025 | OpenCV preprocessing, CNN and YOLO training and evaluation |
| Data Science Intern | Promisive Technologies | 01/2024 to 06/2024 | Data cleaning, quality checks and analysis with pandas and SQL |

### Education and publication

- **M.Sc. Industrial Artificial Intelligence**, Hochschule Albstadt-Sigmaringen, since 09/2026
- **B.E. Computer Science and Engineering**, Sathyabama Institute of Science and Technology, 2022 to 2026
- **IEEE publication (co-author):** *Detection of COVID-19 and Prediction of Post-Recovery Health Issues Using CT Scans*, ICVADV 2026. [doi.org/10.1109/ICVADV67766.2026.11470560](https://doi.org/10.1109/ICVADV67766.2026.11470560)

### Contact

[LinkedIn](https://www.linkedin.com/in/yugandhar-naga-venkat-sai-gutti-790bb6381/) · Germany
