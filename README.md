# 🔐 AI-Based Network Intrusion Detection System (NIDS)

An AI-powered Network Intrusion Detection System that uses Machine Learning to detect malicious network traffic. This project is designed for academic demonstration and showcases how intelligent systems can enhance cybersecurity by identifying abnormal network behavior in real time.

---

## 📌 Problem Title

**AI-Based Network Intrusion Detection System**

---

## ❗ Problem Statement

With the rapid expansion of computer networks and internet-based services, cyber attacks such as Denial of Service (DoS), unauthorized access, malware, and data breaches have become increasingly common. Traditional security mechanisms like firewalls and signature-based intrusion detection systems are often ineffective against new and evolving attacks.

This project aims to address these challenges by developing an AI-based Network Intrusion Detection System that uses Machine Learning techniques to analyze network traffic patterns and detect intrusions automatically and efficiently.

---

## 📖 Project Description

The AI-Based Network Intrusion Detection System (NIDS) is a machine learning–driven cybersecurity solution designed to monitor network traffic and detect malicious activities. The system uses a Random Forest classification algorithm to analyze various network traffic features and classify the traffic as either normal or attack.

The project includes an interactive web-based dashboard developed using Streamlit, allowing users to train the machine learning model, simulate live network traffic, and observe intrusion detection results in real time. The system operates in simulation mode by default, making it easy to demonstrate without external datasets, and can be extended to use real-world datasets such as CIC-IDS2017.

This project demonstrates the application of Artificial Intelligence in cybersecurity and highlights the importance of automated threat detection in modern networks.

---

## 👥 WHO ARE THE END USERS?

- Network Administrators  
- Cybersecurity Analysts  
- IT Security Teams  
- Organizations managing enterprise networks  
- Educational Institutions  
- Students and researchers in cybersecurity  
- Security professionals and researchers  

---

## 🧠 Technology Used

- **Programming Language:** Python  
- **Machine Learning Algorithm:** Random Forest Classifier  
- **Data Processing Libraries:** Pandas, NumPy  
- **Web Framework:** Streamlit  
- **Visualization Libraries:** Matplotlib, Seaborn  
- **Development Environment:** Visual Studio Code  
- **Dataset (Optional):** CIC-IDS2017  

---

## ⚙️ System Workflow

1. Network traffic data is loaded (simulated or real).
2. Data is preprocessed and prepared for training.
3. A Random Forest model is trained to classify traffic.
4. Live traffic parameters are provided by the user.
5. The system predicts whether traffic is normal or an intrusion.
6. Results are displayed on an interactive dashboard.

---

## 🧪 Data Modes

### ✅ Simulation Mode (Default)
- Uses randomly generated network traffic data
- No dataset download required
- Best suited for demos, exams, and project submission

### 🔁 Real Dataset Mode (Optional)
- Dataset: CIC-IDS2017
- Can be integrated by modifying the data loading function
- Suitable for advanced experimentation and research

---

## ▶️ How to Run the Project

```bash
pip install -r requirements.txt
streamlit run nids_main.py
````

The application will launch in your browser at:

```
http://localhost:8501
```

---

## 📸 Screenshots

<img width="1919" height="1020" alt="Screenshot 2026-01-02 210926" src="https://github.com/user-attachments/assets/39398cc3-00a8-427d-bf44-5254e1924657" />
<img width="1917" height="1014" alt="Screenshot 2026-01-02 211037" src="https://github.com/user-attachments/assets/ef8cbb7f-c556-42d3-a21f-a197fbaa7f2c" />

## 🚀 Applications

* Academic project demonstration
* Cybersecurity training
* Network traffic analysis
* Intrusion detection simulation
* Machine learning model evaluation

---

## 🌟 Advantages

* Automated intrusion detection
* Detects unknown and suspicious attacks
* Real-time interactive dashboard
* Scalable and extendable
* Easy to deploy and use

---

## 🔮 Future Enhancements

* Integration with real-time packet capture tools
* Deep learning models (CNN, LSTM)
* Multi-class attack detection
* Cloud deployment
* Alert and notification system

---

## 📚 References

* Python Documentation: [https://docs.python.org/3/](https://docs.python.org/3/)
* Streamlit Documentation: [https://docs.streamlit.io/](https://docs.streamlit.io/)
* Scikit-learn: [https://scikit-learn.org/](https://scikit-learn.org/)
* CIC-IDS2017 Dataset: [https://www.unb.ca/cic/datasets/ids-2017.html](https://www.unb.ca/cic/datasets/ids-2017.html)

---


