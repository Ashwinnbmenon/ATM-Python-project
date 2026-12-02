# 🌈 ATM Banking System
### ⚡ Next-Generation Console Banking Experience | Python & OOP

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&color=0:0F172A,25:2563EB,55:7C3AED,80:DB2777,100:F97316&text=ATM%20BANKING%20SYSTEM&fontSize=48&fontColor=FFFFFF&fontAlignY=38&desc=SMART%20BANKING%20%7C%20POWERED%20BY%20PYTHON&descSize=17&descColor=E0F2FE&descAlignY=60" width="100%" alt="ATM Banner"/>

<br/>

[![Python](https://img.shields.io/badge/PYTHON-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![OOP](https://img.shields.io/badge/OBJECT--ORIENTED-PROGRAMMING-7C3AED?style=for-the-badge)](https://en.wikipedia.org/wiki/Object-oriented_programming)
[![Jupyter](https://img.shields.io/badge/JUPYTER-NOTEBOOK-F97316?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Colab](https://img.shields.io/badge/GOOGLE-COLAB-FACC15?style=for-the-badge&logo=googlecolab&logoColor=black)](https://colab.research.google.com/)

<br/>

**💳 Banking made simple. Coding made powerful.**

[Explore Project](https://github.com/Ashwinnbmenon/ATM-Python-project) • [Report an Issue](https://github.com/Ashwinnbmenon/ATM-Python-project/issues)

</div>

---

## 💎 01 | Project Overview

Welcome to the **ATM Banking System**, a Python-powered console application that simulates essential ATM banking operations using Object-Oriented Programming.

Experience a simple banking environment with PIN authentication, balance inquiry, deposits, and withdrawals.

Designed to demonstrate how Python fundamentals can be transformed into a practical application.

## 🚀 02 | Features

<table>
<tr>
<td align="center" width="50%">

### 🔐 Authentication

Secure PIN verification before accessing ATM operations.

</td>
<td align="center" width="50%">

### 💰 Balance Inquiry

View the current available account balance.

</td>
</tr>
<tr>
<td align="center" width="50%">

### 💸 Cash Withdrawal

Withdraw money with balance validation.

</td>
<td align="center" width="50%">

### 💵 Cash Deposit

Add money to the account with amount validation.

</td>
</tr>
<tr>
<td align="center" width="50%">

### 🛡️ Error Handling

Handle invalid inputs and prevent overdrafts.

</td>
<td align="center" width="50%">

### 🚪 Safe Exit

End the ATM session through the exit option.

</td>
</tr>
</table>

## 🖥️ 03 | ATM Dashboard

```text
╭──────────────────────────────────────╮
│                                      │
│          ✨ DIGITAL BANKING          │
│             ATM TERMINAL             │
│                                      │
├──────────────────────────────────────┤
│                                      │
│       🔹 1. CHECK BALANCE             │
│       🔹 2. DEPOSIT MONEY             │
│       🔹 3. WITHDRAW MONEY            │
│       🔹 4. EXIT                      │
│                                      │
├──────────────────────────────────────┤
│                                      │
│        SELECT YOUR OPERATION         │
│                                      │
╰──────────────────────────────────────╯
```

## 🔄 04 | System Workflow

```mermaid
flowchart TD
    A([🚀 START]) --> B[🔐 Enter PIN]
    B --> C{PIN Correct?}
    C -->|No| D[❌ Access Denied]
    D --> B
    C -->|Yes| E[💎 ATM Dashboard]
    E --> F{Choose Operation}
    F -->|Balance| G[💰 Display Balance]
    F -->|Deposit| H[💵 Enter Amount]
    F -->|Withdraw| I[💸 Enter Amount]
    F -->|Exit| J([🚪 END])
    G --> E
    H --> K{Valid Amount?}
    K -->|Yes| L[Update Balance]
    K -->|No| M[⚠️ Error Message]
    L --> E
    M --> E
    I --> N{Sufficient Funds?}
    N -->|Yes| O[Deduct Balance]
    N -->|No| P[⚠️ Insufficient Funds]
    O --> E
    P --> E

    style A fill:#2563EB,color:#fff,stroke:#60A5FA
    style E fill:#7C3AED,color:#fff,stroke:#C4B5FD
    style J fill:#059669,color:#fff,stroke:#6EE7B7
    style D fill:#DC2626,color:#fff,stroke:#FCA5A5
    style P fill:#DB2777,color:#fff,stroke:#F9A8D4
```

## 🧰 05 | Tech Stack

| Technology | Application |
|---|---|
| 🐍 Python 3 | Core development |
| 🧱 OOP | Classes and objects |
| 📓 Jupyter | Notebook environment |
| ☁️ Google Colab | Cloud execution |
| 🐙 GitHub | Source code management |

## 🧠 06 | Concepts Applied

- Classes and Objects
- Constructors and Instance Variables
- Methods and Encapsulation
- Conditional Statements
- Loops and Iterations
- User Input and Output
- Input Validation
- Banking Transaction Logic

## ⚡ 07 | Installation & Execution

**Step 1 — Clone the repository**

```bash
git clone https://github.com/Ashwinnbmenon/ATM-Python-project.git
```

**Step 2 — Open project directory**

```bash
cd ATM-Python-project
```

**Step 3 — Install Jupyter**

```bash
pip install notebook
```

**Step 4 — Launch notebook**

```bash
jupyter notebook atm-banking-system.ipynb
```

Alternatively, upload the notebook to [Google Colab](https://colab.research.google.com/) and execute its cells.

## 🔑 08 | Demo Access

<div align="center">

| Credential | Demo Value |
|:---:|:---:|
| 🔐 ATM PIN | `2005` |

</div>

> ⚠️ This is a demonstration credential only. Do not use real banking credentials.

## 📁 09 | Project Structure

```text
ATM-Python-project/
│
├── 📄 README.md
│
└── 📓 atm-banking-system.ipynb
```

## 🌟 10 | Future Enhancements

- [ ] 👥 Multiple customer accounts
- [ ] 📜 Transaction history
- [ ] 🔑 Change PIN functionality
- [ ] 🗄️ Database integration
- [ ] 🖥️ Graphical user interface
- [ ] 🛡️ Improved authentication and security
- [ ] 🧪 Automated unit testing

## 🎯 11 | Project Goal

To develop practical Python programming skills by creating a simple ATM simulation that demonstrates Object-Oriented Programming, authentication, transaction processing, and validation.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=100&color=0:2563EB,50:7C3AED,100:DB2777&text=BUILT%20WITH%20%F0%9F%92%9C%20AND%20PYTHON&fontColor=FFFFFF&fontSize=24" width="100%" alt="Built with Python"/>

### 👨‍💻 Created by Ashwinn B Menon

[![Portfolio](https://img.shields.io/badge/🌐_PORTFOLIO-2563EB?style=for-the-badge)](https://ashwinnbmenonportfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-7C3AED?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/ashwinn-b-menon)
[![GitHub](https://img.shields.io/badge/GITHUB-DB2777?style=for-the-badge&logo=github)](https://github.com/Ashwinnbmenon)

**⭐ If you like this project, give it a star!**

</div>
