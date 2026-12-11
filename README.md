<div align="center">

![Rohan M AI & ML Builder Banner](assets/profile_banner.png)

**B.Tech AI & ML Student @ Srinivas University · Building Reliable AI/ML, LLM Evaluation & Systems Engineering Tools**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rohanm05-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/rohanm05/)
[![Email](https://img.shields.io/badge/Email-rohantheking85%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:rohantheking85@gmail.com)

</div>

---

I build **Python AI/ML systems, resilience simulators, and evaluation benchmarks** focused on a practical question: **when do models, LLM prompts, API retries, and heuristics break under shift, noise, or overload?**

## Flagship Showcase Projects

| Project | Domain & Problem Solved | Verified Result | Stack |
| :--- | :--- | :--- | :--- |
| **[RAG-Eval-Bench](https://github.com/rohan-engineer/rag-eval-bench)** | **RAG Safety:** Retrieval + abstention on unanswerable traps | Cuts hallucinations **100.0% → 6.2%**; **0.968 Abstention F1**; **98.4% E2E** | Python, BM25/RRF, Streamlit, Pytest |
| **[Context-Rot-Lab](https://github.com/rohan-engineer/context-rot-lab)** | **LLM Context:** Lost-in-the-Middle & token bloat pruning | Cuts tokens **3,828 → 133 (-96.5%)** while lifting recall **87.7% → 99.5%** | Python, BM25, Edge-Anchor, Streamlit |
| **[RetryStorm-Sim](https://github.com/rohan-engineer/retrystorm-sim)** | **Distributed Systems:** Retry amplification & outage recovery | **CircuitGuard** cuts p99 **94.6s → 185 ms**; **87.0%** success; **1.0s** recovery | Python, Discrete Sim, Streamlit, Pytest |
| **[ML-Sandbox-Studio](https://github.com/rohan-engineer/ml-sandbox-studio)** | **Interactive Web Lab:** Optimizer, imbalance & overfitting traps | Zero-setup **HTML5 Canvas** app + Python numerical verification (`3/3` pytest) | HTML5 Canvas, JS, NumPy, Pytest |
| **[ShiftGuard-CV](https://github.com/rohan-engineer/shiftguard-cv)** | **Computer Vision:** 7-corruption image stress lab | Mean perturbed accuracy **66.8% → 92.1%**; 1px shift **40.9% → 96.9%** | Python, Scikit-learn, SciPy, Streamlit |
| **[ChurnIQ](https://github.com/rohan-engineer/churniq)** | **Deep Learning + Audit:** Telco churn + 2,043-account calibration | **161/200 (80.5%)** capture; **0.842 ROC-AUC**; caught **-11.24 pp** band gap | TensorFlow, Keras, Flask, Pytest |
| **[Visual Algorithm Lab](https://github.com/rohan-engineer/visual-algorithm-lab)** | **Algorithms:** Image quantization & transit graph routing | K-Means **28.17 dB** PSNR; cuts transfers **3 → 1**; A* prunes **-18%** states | Python, NumPy, Matplotlib, Streamlit |
| **[DevVault + ML Lab](https://github.com/rohan-engineer/DevVault)** | **Backend API + ML:** Flask/MongoDB API & 5 failure labs | **21/21** API tests passing; InkShift **40.9% → 91.3%**; SearchLab false hits **12 → 2** | Python, Flask, MongoDB, Scikit-learn |
| **[Contact Management](https://github.com/rohan-engineer/Contact-management-system)** | **Relational SQL:** 3NF schema + account-scoped duplicate review | **7 normalized tables**, 10 SQL queries, **5/5** duplicate regression tests | SQL, SQLite, Python, Node.js |

---

## Featured Visual Highlights

<table>
  <tr>
    <td width="50%" align="center">
      <b>RAG-Eval-Bench · Abstention vs Hallucinations</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/rag-eval-bench/main/assets/retriever_comparison.png" alt="RAG-Eval-Bench Comparison"/>
    </td>
    <td width="50%" align="center">
      <b>RetryStorm-Sim · Retry Storm vs CircuitGuard</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/retrystorm-sim/main/assets/outage_timeline.png" alt="RetryStorm Timeline"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>Context-Rot-Lab · Depth U-Curve & Pruning</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/context-rot-lab/main/assets/depth_u_curve.png" alt="Context-Rot U Curve"/>
    </td>
    <td width="50%" align="center">
      <b>ML-Sandbox-Studio · Three Visual ML Traps</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/ml-sandbox-studio/main/assets/three_ml_traps.png" alt="ML Sandbox Traps"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>ChurnIQ · 5-Band Calibration Audit</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/churniq/main/reports/audit_calibration_chart.png" alt="ChurnIQ Calibration"/>
    </td>
    <td width="50%" align="center">
      <b>ShiftGuard-CV · 7-Corruption Accuracy Matrix</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/shiftguard-cv/main/assets/robustness_heatmap.png" alt="ShiftGuard-CV Heatmap"/>
    </td>
  </tr>
</table>

---

## Core Engineering Toolkit

- **ML, LLMs & Evaluation:** Python, TensorFlow/Keras, Scikit-learn, NumPy, Pandas, Calibration & Bootstrap Audits, Hybrid RRF & Context Pruning
- **Systems, Backend & Data:** Flask, REST APIs, Retry Budgets & Circuit Breakers, MongoDB, SQLite / SQL (3NF), Pytest, GitHub Actions CI
- **Interactive UI & Visuals:** HTML5 Canvas, JavaScript, Streamlit, Matplotlib, Pillow
