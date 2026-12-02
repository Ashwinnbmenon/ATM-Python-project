<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:022C22,45:047857,100:FBBF24&text=ATM%20Banking%20System&fontColor=ECFDF5&fontSize=54&fontAlignY=38&desc=Console%20ATM%20built%20with%20Python%20%26%20OOP&descSize=20&descAlignY=60&descColor=FDE68A" alt="ATM Banking System"/>

<a href="https://github.com/Ashwinnbmenon/ATM-Python-project">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=FBBF24&center=true&vCenter=true&width=640&lines=%3E+Enter+your+PIN...;%3E+Deposit%2C+withdraw+%26+check+balance;%3E+Secure.+Validated.+Object-Oriented." alt="Typing animation"/>
</a>

<br/>

<img src="https://img.shields.io/badge/Python-022C22?style=for-the-badge&logo=python&logoColor=FBBF24" alt="Python"/>
<img src="https://img.shields.io/badge/OOP-022C22?style=for-the-badge&logoColor=34D399" alt="OOP"/>
<img src="https://img.shields.io/badge/Jupyter-022C22?style=for-the-badge&logo=jupyter&logoColor=FBBF24" alt="Jupyter"/>
<img src="https://img.shields.io/badge/Google_Colab-022C22?style=for-the-badge&logo=googlecolab&logoColor=34D399" alt="Google Colab"/>

</div>

<br/>

## 🏦 About

A simple **console-based ATM banking system** built with **Python** and **Object-Oriented Programming**. It works like a real ATM: verify your PIN, check your balance, deposit and withdraw money, with validation that blocks bad input and overdrafts.

```text
╔══════════════════════════════════╗
║          ATM  MAIN MENU          ║
╠══════════════════════════════════╣
║   1.  Check Balance              ║
║   2.  Deposit Money              ║
║   3.  Withdraw Money             ║
║   4.  Exit                       ║
╚══════════════════════════════════╝
```

<sub>Illustrative menu to show the idea. See the notebook for the exact output.</sub>

---

## 💳 Features

<table>
  <tr>
    <td align="center" width="25%">🔐<br/><b>PIN authentication</b><br/><sub>Verifies the PIN before access</sub></td>
    <td align="center" width="25%">💰<br/><b>Check balance</b><br/><sub>Shows current account balance</sub></td>
    <td align="center" width="25%">💵<br/><b>Deposit</b><br/><sub>Add money to the account</sub></td>
    <td align="center" width="25%">💸<br/><b>Withdraw</b><br/><sub>Only if funds are sufficient</sub></td>
  </tr>
  <tr>
    <td align="center">⚠️<br/><b>Balance validation</b><br/><sub>Blocks overdrafts</sub></td>
    <td align="center">❌<br/><b>Input validation</b><br/><sub>Handles invalid amounts and choices</sub></td>
    <td align="center">🚪<br/><b>Safe exit</b><br/><sub>Leave the ATM cleanly</sub></td>
    <td align="center">🧱<br/><b>OOP design</b><br/><sub>Classes, methods, encapsulation</sub></td>
  </tr>
</table>

---

## 🧠 How It Works

```mermaid
flowchart TD
    A([Insert card]) --> B{Enter PIN}
    B -- Wrong --> X[Access denied]
    B -- Correct --> C[Main menu]
    C --> D[Check balance]
    C --> E[Deposit]
    C --> F[Withdraw]
    C --> G[Exit]
    F --> H{Enough balance?}
    H -- Yes --> I[Cash dispensed]
    H -- No --> J[Insufficient funds]
    style A fill:#022C22,stroke:#FBBF24,color:#fff
    style B fill:#022C22,stroke:#FBBF24,color:#fff
    style I fill:#022C22,stroke:#34D399,color:#fff
    style X fill:#022C22,stroke:#F87171,color:#fff
    style J fill:#022C22,stroke:#F87171,color:#fff
```

---

## 🚀 How to Run

<details open>
<summary><b>☁️ Google Colab (easiest)</b></summary>

1. Download or clone this repository.
2. Open `atm-banking-system.ipynb` in **Google Colab**.
3. Run the notebook cells in order.
4. Enter the PIN and follow the ATM menu.

</details>

<details>
<summary><b>📓 Jupyter Notebook / JupyterLab</b></summary>

```bash
git clone https://github.com/Ashwinnbmenon/ATM-Python-project.git
cd ATM-Python-project
jupyter notebook atm-banking-system.ipynb
```

Run the cells in order.

</details>

### 🔑 Demo PIN

```text
PIN: 2005
```

> ⚠️ This PIN is for the demo only. Never use real banking credentials.

---

## 🧰 Concepts Demonstrated

| 🧱 OOP | 🧮 Logic | 🛡️ Safety |
|:-------|:---------|:----------|
| Classes and objects | Conditional statements | PIN authentication |
| Constructors | Loops | Input validation |
| Methods | User input | Balance checks |
| Encapsulation | Transaction handling | |

---

## 📂 Project Structure

```text
ATM-Python-project/
│
├── README.md
└── atm-banking-system.ipynb
```

## 🎯 Objective

To demonstrate Python fundamentals, Object-Oriented Programming, user authentication, input validation and basic banking transaction handling through a simple ATM simulation.

---

<div align="center">

### 👨‍💻 Built by **Ashwinn B Menon**

<a href="https://ashwinnbmenonportfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-022C22?style=for-the-badge&logo=vercel&logoColor=34D399" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/ashwinn-b-menon"><img src="https://img.shields.io/badge/LinkedIn-022C22?style=for-the-badge&logo=linkedin&logoColor=FBBF24" alt="LinkedIn"/></a>
<a href="https://github.com/Ashwinnbmenon"><img src="https://img.shields.io/badge/GitHub-022C22?style=for-the-badge&logo=github&logoColor=34D399" alt="GitHub"/></a>

<sub>⭐ Star the repo if it helped!</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:FBBF24,50:047857,100:022C22&section=footer" alt="Footer"/>

</div>
