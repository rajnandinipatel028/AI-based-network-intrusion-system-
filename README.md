# AI-Based Network Intrusion Detection System (NIDS)

An AI-powered system for detecting malicious network activity using a **Random Forest model** and an interactive **Streamlit dashboard**. Supports both **simulated** and **real-world data (CIC-IDS2017)**.

---

## 🚀 Quick Start

```bash
# Clone and open the project
git clone https://github.com/yourusername/AI_NIDS_Project.git
cd AI_NIDS_Project

# Install dependencies
pip install pandas numpy scikit-learn streamlit seaborn matplotlib

# Run the dashboard
streamlit run nids_main.py
```

Access at [http://localhost:8501](http://localhost:8501)

---

## ⚙️ Features

- Real-time Intrusion Detection Dashboard  
- Machine Learning with Random Forest  
- Data Simulation or CIC-IDS2017 Integration  
- Visual Performance Metrics via Seaborn & Matplotlib  

---

## 🧠 Using Real Data

1. Download the dataset from [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)  
2. Place the CSV file in the project root  
3. Edit `load_data()` in `nids_main.py`:

```python
df = pd.read_csv('Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv')
```

---

## 🩻 Common Issues

| Problem | Fix |
|----------|-----|
| `'streamlit' not recognized` | Add Python to PATH or run `python -m streamlit run nids_main.py` |
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` |
| Browser won’t open | Visit [http://localhost:8501](http://localhost:8501) manually |

---

## 📜 License

Open source for research and academic purposes.  
Include your license file here.
