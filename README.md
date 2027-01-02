# Hi, I'm Aniket Salunkhe

Mechanical Engineering graduate + C-DAC PGCP-AC (Advanced Computing), based in Pune. I build backend and AI-powered applications with Java, Python, Spring Boot, and React.

## Featured Projects

### [Tactical Telemetry Engine](https://github.com/aniket12342004/tactical-telemetry-engine)

video link - https://github.com/aniket12342004

Drones that stream position at a fixed rate waste bandwidth and still look jumpy when packets are lost. This project replaces fixed-rate streaming with physics: both ends predict the drone's motion and only communicate when reality disagrees with the prediction.

- **Python edge node:** simulates 3D flight at 50 Hz with kinematic dead reckoning, sending a compact 52-byte binary UDP packet only when the predicted position drifts beyond a 0.5 m threshold (plus a periodic heartbeat), instead of streaming every tick.
- **"Bad Radio" link proxy:** fault injection between the two ends — 40% packet loss, 50-250 ms jitter, and out-of-order delivery — so the system is tested against a realistic degraded link, not a perfect one.
- **Java ground station:** decodes packets with `ByteBuffer`, tracks drones in a `ConcurrentHashMap`, drops stale/out-of-sequence packets, compensates for network lag, blends corrections into the predicted track instead of snapping, and raises geofence and link-loss alerts.

**Benchmark:** 99.33% bandwidth saved (988 bytes sent vs 147,000 bytes for fixed-rate streaming), 1.11 m mean tracking error, and 47 µs p50 packet processing on the ground station. This is a simulation with fault injection, not real flight hardware.

### [Society Management System](https://github.com/CDAC-Project20/Society-Management-System)
Full-stack housing society platform built by our C-DAC team with React, Spring Boot microservices, Express, and MySQL.

**My contribution:**
- Backend login flow (`POST /api/auth/login`) with BCrypt password verification, inactive-account rejection, and role resolution
- AI-powered complaint analysis using Spring AI + Google Gemini, grounded with a lightweight in-memory RAG retriever over society bylaw/SLA rules, with validation against real complaint IDs
- REST endpoints and database relations in the team codebase
- Frontend updates for raising and reviewing complaints, plus a unit test for the AI analysis service

### [CiteGuard - Document & Log Triage](https://github.com/aniket12342004/citeguard-doc-triage)
Cited document and log Q&A with hybrid BM25 + TF-IDF retrieval, page/line citations, abstention on low confidence, and an automated eval benchmark (citation and refusal accuracy). Python, Streamlit, PyMuPDF, Pydantic. Live demo: https://citeguard-doc-triage-tzw4q7st2tmdysjeludiam.streamlit.app/

### [AI-Powered Smart Scissor Jack](https://github.com/aniket12342004/ai-smart-scissor-jack)
Predictive-maintenance simulation for a motorised scissor jack using Python, FastAPI, Scikit-learn, Spring Boot, and React, with ML-based motor fault detection on simulated telemetry.

## Tech Stack

- **Languages:** Java, Python, SQL, JavaScript, C#, C/C++
- **Backend:** Spring Boot, Spring Data JPA, Spring AI, FastAPI, REST APIs
- **Frontend:** React, HTML, CSS
- **Database:** MySQL
- **AI/ML:** Generative AI, Scikit-learn, Pandas, NumPy
- **Tools:** Git, GitHub, AutoCAD, Power BI, MATLAB

## Background

- Software & Automation Intern at Scantech Automation — CNC/VMC industrial software, G-code/M-code, testing and validation
- B.E. Mechanical Engineering, Sinhgad College of Engineering, SPPU
- C-DAC PGCP-AC with GenAI certification

## Connect

- LinkedIn: https://linkedin.com/in/aniket-salunkhe-681a7838a
- GitHub: https://github.com/aniket12342004
