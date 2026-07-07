# DarkScope – Dark Web Exposure Awareness Simulator

An educational cybersecurity web application that demonstrates how exposed credentials may appear in breach datasets and teaches users about credential exposure risks through safe, ethical simulations.

> **Note:** DarkScope uses only **synthetic (fake)** breach data for educational purposes. It does **not** access the real Dark Web, real breach databases, or real user credentials.

---

## Project Overview

DarkScope is designed to raise cybersecurity awareness by simulating credential exposure scenarios in a controlled environment. The application enables users to securely register, authenticate using Multi-Factor Authentication (MFA), and check whether an email exists within a synthetic breach dataset. The simulator also maps credential exposure scenarios to relevant **MITRE ATT&CK** techniques and presents cybersecurity insights inspired by the **Verizon Data Breach Investigations Report (DBIR)**.

The project bridges the gap between cybersecurity theory and practical awareness while maintaining ethical and privacy-focused principles.

---

## Features

- Secure user registration and login
- Password hashing for secure credential storage
- Multi-Factor Authentication (MFA) using Time-based One-Time Password (TOTP)
- QR Code generation for authenticator applications
- Email exposure scanner using a synthetic breach dataset
- Simulated breach detection results with security recommendations
- MITRE ATT&CK technique mapping
- Interactive cybersecurity dashboard
- Threat Library for cybersecurity awareness
- Responsive web interface built using Bootstrap

---

## Technology Stack

| Category | Technologies |
|----------|--------------|
| Backend | Python, Flask |
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript |
| Database | SQLite |
| Security | PyOTP, QR Code Library, Password Hashing |
| Visualization | Chart.js |
| Cybersecurity Frameworks | MITRE ATT&CK, Verizon DBIR |

---

## Project Structure

```text
DarkScope/
│
├── app.py
├── database.py
├── threat_intel.py
├── requirements.txt
├── README.md
│
├── data/
│   └── app.db
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   ├── index.html
│   ├── register.html
│   ├── login.html
│   ├── mfa_setup.html
│   ├── mfa_verify.html
│   ├── dashboard.html
│   ├── scan.html
│   ├── warning.html
│   └── learn.html
│
└── screenshots/
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Krishna-sec/DarkScope.git
```

Move into the project directory:

```bash
cd DarkScope
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

Open your browser and visit:

```
http://localhost:5000
```

The SQLite database is automatically created and populated with synthetic breach records during the first execution.

---

## How to Use

1. Register a new account.
2. Scan the generated QR Code using an authenticator application (Google Authenticator, Microsoft Authenticator, Authy, etc.).
3. Verify the generated One-Time Password (OTP).
4. Log in to your account.
5. Navigate to the Email Exposure Scanner.
6. Enter one of the demo email addresses available in the application.
7. View the simulated breach result and associated MITRE ATT&CK techniques.
8. Explore the Threat Library to learn about common cyber threats and attack techniques.

---

## Screenshots

> Add your application screenshots here.

### Home Page

![Home Page](screenshots/home.png)

### Registration

![Registration](screenshots/register.png)

### Login

![Login](screenshots/login.png)

### Dashboard

![Dashboard](screenshots/dashboard.png)

### Email Exposure Scanner

![Scanner](screenshots/scanner.png)

### Breach Detection Result

![Result](screenshots/result.png)

### Threat Library

![Threat Library](screenshots/threat-library.png)

---

## Learning Outcomes

This project demonstrates practical experience with:

- Python Web Development
- Flask Framework
- SQLite Database Integration
- Secure User Authentication
- Multi-Factor Authentication (MFA)
- Password Hashing
- Cybersecurity Awareness
- MITRE ATT&CK Framework
- Data Visualization
- Responsive Web Development

---

## Cybersecurity Frameworks

DarkScope incorporates industry-recognized cybersecurity resources, including:

- MITRE ATT&CK Framework
- Verizon Data Breach Investigations Report (DBIR)

These frameworks are used solely for educational awareness and simulated attack mapping.

---

## Disclaimer

DarkScope is an educational cybersecurity awareness simulator.

- No real leaked credentials are stored or processed.
- No real Dark Web resources are accessed.
- All breach records are synthetic and generated solely for demonstration purposes.
- This project is intended for cybersecurity education and awareness only.

---

## Team

- Krishna
- Devender Singh Shekhawat
- Paras
- Kanika Sharma

---

## License

This project is developed for educational purposes as part of the Master of Computer Applications (MCA) program at Lovely Professional University.
