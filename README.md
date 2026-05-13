# 🏥 Hospital Resource Allocation using Reinforcement Learning

**Implementation and Evaluation of Deep Q-Network (DQN) and Tabular Q-Learning for Dynamic Hospital Resource Allocation**

A complete end-to-end Reinforcement Learning solution formulated as a **Markov Decision Process (MDP)** using real-world hospital data.

---

## 📋 Project Overview

This project models hospital resource management as a Markov Decision Process and solves it using two Reinforcement Learning algorithms:

- **Tabular Q-Learning**
- **Deep Q-Network (DQN)**

The agent learns to make optimal decisions on resource allocation to balance **patient safety**, **operational efficiency**, and **cost control** under fluctuating patient demand.

**Key Actions the Agent Can Take:**
- Increase Beds
- Hire Staff
- Order Medicines
- Refer Patients
- Do Nothing

---

## ✨ Features

- ✅ Real-world Goa Government Hospital HMIS Data (2012–2020)
- ✅ Custom threshold-based reward function prioritizing patient safety
- ✅ Tabular Q-Learning with saved Q-table
- ✅ Deep Q-Network (PyTorch) implementation
- ✅ Interactive recommendation tool (Colab Form)
- ✅ Comprehensive visualizations: Learning curves, reward distributions, policy performance, decision strategies
- ✅ Model saving & loading for deployment
- ✅ Full Jupyter Notebook with step-by-step execution

---

## 📊 Dataset

- **Source**: Goa Government Hospital Management Information System (HMIS) Data
- **Time Period**: 2012–2020
- **File**: `merged_goa_hmis_data.csv`
- Contains monthly indicators across various medical services (ANC, OPD, IPD, emergencies, etc.)
- Patient demand time series is extracted and combined with simulated hospital metrics (beds, staff, medicines, budget) to create training states.

---

## 🛠️ Technologies Used

- Python 3
- Pandas, NumPy, Matplotlib
- PyTorch (for DQN)
- Jupyter Notebook

---

## 📁 Project Structure

Hospital-RL-Resource-Allocation/


├── RL_project.ipynb          # Main Jupyter Notebook (All code + visualizations)


├── merged_goa_hmis_data.csv  # Dataset (not included in repo due to size)


├── hospital_rl_q_table.npy   # Saved Q-Table


├── RL_Project.pdf            # Full Project Report


├── README.md


└── images/                   # Screenshots of results (optional)


**🚀 How to Run**

Clone the repository

git clone https://github.com/Ankush703-web/Goa_hospital_resource_allocation_system_using_hmis_goa_dataset_reinforcement_learning_project.git

cd Goa_hospital_resource_allocation_system_using_hmis_goa_dataset_reinforcement_learning_project

Open the Notebook

Upload to Google Colab (recommended) or run locally with Jupyter.

Run all cells in RL_project.ipynb

Use the Interactive Tool

Scroll to the bottom of the notebook and use the form to input current hospital metrics and get RL recommendations.



📈 Key Results

Rapid convergence of both Q-Learning and DQN agents

"Refer Patients" and "Order Medicines" emerge as critical actions during high demand

Strong prioritization of patient safety (referrals above 120% utilization)

Stable policy performance across time steps

DQN shows better generalization for long-horizon planning

Q-learning outperformed DQN giving better decisions

(See RL_Project.pdf and notebook outputs for detailed graphs: Learning curves, Q-table heatmap, reward boxplots, and comparative decision strategies.)

🎯 Use Cases

Crisis management during patient surges

Monthly budget planning and resource justification

Real-time decision support for hospital administrators

Training tool for understanding resource trade-offs


👥 Authors

Ankush Uday Naik - M.Sc. Artificial Intelligence, Goa University

Ritesh Gawade - M.Sc. Artificial Intelligence, Goa University

Babi Chari - M.Sc. Artificial Intelligence, Goa University


📄 Citation / Report

Full project report is available in RL_Project.pdf.

Published as part of academic work at Goa University.

📜 License

This project is open for educational and research purposes. Feel free to use and extend it.

Made with ❤️ for better healthcare resource management using AI

Using real Goa Government Hospital data (2012–2020) to build practical AI solutions for public health systems.
