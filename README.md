<div align="center">

![Rohan M AI & ML Builder Banner](assets/profile_banner.png)

**B.Tech AI & ML Student @ Srinivas University · Seeking AI/ML & Evaluation Engineering Internships**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rohanm05-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/rohanm05/)
[![Email](https://img.shields.io/badge/Email-rohantheking85%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:rohantheking85@gmail.com)

</div>

---

I build **Python AI/ML systems and evaluation harnesses** focused on a practical question: **when do models, retrieval pipelines, and heuristics break under distribution shift, typos, and unanswerable inputs?**

## Flagship Projects

| Project | Core Problem Solved | Verified Result | Stack |
| :--- | :--- | :--- | :--- |
| **[RAG-Eval-Bench](https://github.com/rohan-engineer/rag-eval-bench)** | Benchmarking retrieval + abstention on clean, typo, distractor & unanswerable queries | Cuts trap hallucinations **100.0% → 6.2%**; **0.968 Abstention F1**; **98.4% Strict E2E** | Python, BM25/RRF, Streamlit, Pytest |
| **[ShiftGuard-CV](https://github.com/rohan-engineer/shiftguard-cv)** | Vision corruption stress lab (shift, blur, cutout, noise, contrast) | Hardened models lift mean perturbed accuracy **66.8% → 92.1%**; 1px shift **40.9% → 96.9%** | Python, Scikit-learn, SciPy, Streamlit |
| **[ChurnIQ](https://github.com/rohan-engineer/churniq)** | Telecom churn prediction + 2,043-account calibration & capacity audit | **161/200 (80.5%)** top-risk capture (95% bootstrap 75–86%); **0.842 ROC-AUC**; caught **-11.24 pp** band gap | TensorFlow, Scikit-learn, Flask, Pytest |
| **[Visual Algorithm Lab](https://github.com/rohan-engineer/visual-algorithm-lab)** | Reproducible benchmarks for image quantization & multi-line transit routing | K-Means **28.17 dB** PSNR at `k=16`; Transfer-aware routing cuts transfers **3 → 1**; A* prunes **-18%** states | Python, NumPy, Matplotlib, Streamlit |
| **[DevVault + ML Lab](https://github.com/rohan-engineer/DevVault)** | Flask + MongoDB project API & 5 failure-mode micro-benchmarks | **21/21** API tests passing; InkShift **40.9% → 91.3%**; SearchLab false hits **12 → 2** | Python, Flask, MongoDB, Scikit-learn |\n| **[ReviewBudget](https://github.com/rohan-engineer/DevVault/tree/main/ml-lab/reviewbudget)** | Interactive capacity constrained triage comparison | Synthetic demo reports precision, recall and group selection rates; CSV export | HTML, CSS, JavaScript, Canvas |
| **[Contact Management](https://github.com/rohan-engineer/Contact-management-system)** | Strict 3NF relational schema + account-scoped duplicate review | **7 normalized tables**, 10 analytical SQL queries, **5/5** duplicate regression tests | SQL, SQLite, Python, Node.js |

---

## Featured Visual Highlights

<table>
  <tr>
    <td width="50%" align="center">
      <b>RAG-Eval-Bench · Abstention vs Hallucinations</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/rag-eval-bench/main/assets/retriever_comparison.png" alt="RAG-Eval-Bench Comparison"/>
    </td>
    <td width="50%" align="center">
      <b>ShiftGuard-CV · 7-Corruption Accuracy Matrix</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/shiftguard-cv/main/assets/robustness_heatmap.png" alt="ShiftGuard-CV Heatmap"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>ChurnIQ · 5-Band Calibration Audit</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/churniq/main/reports/audit_calibration_chart.png" alt="ChurnIQ Calibration"/>
    </td>
    <td width="50%" align="center">
      <b>Visual Algorithm Lab · Image Quantization</b><br/>
      <img src="https://raw.githubusercontent.com/rohan-engineer/visual-algorithm-lab/main/assets/quantization_comparison.png" alt="Visual Algorithm Lab"/>
    </td>
  </tr>
</table>

---

## Core Engineering Toolkit

- **ML & Evaluation:** Python, TensorFlow/Keras, Scikit-learn, NumPy, Pandas, Calibration & Bootstrap Audits, Hybrid RRF Retrieval
- **Backend & Data:** Flask, REST APIs, MongoDB, SQLite / SQL (3NF), Pytest, GitHub Actions CI
- **Visualization & Demos:** Streamlit, Matplotlib, Pillow, Chart.js
