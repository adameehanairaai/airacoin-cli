# ⚡ Airacoincli — Built Natively in My Own Programming Language (AiraLang)

![Language](https://shields.io)
![Creator](https://shields.io)
![Status](https://shields.io)

**AiraPulse** is a real-time cryptocurrency price tracker and automated logger built **100% natively using AiraLang**—a custom programming language designed and created by me. 

This project showcases the real-world capabilities of **AiraLang**, demonstrating how effortlessly it handles live REST API requests, JSON parsing, system timestamps, and local file I/O without relying on any external third-party libraries.

---

## 🌟 Why This Project Matters

Most developers build projects *using* existing languages—this project was built to prove the power, clean syntax, and practicality of **my own programming language (AiraLang)** in solving real-world tasks like live market data fetching and persistent logging.

---

## ✨ Key Features

- **100% Native AiraLang Code:** Written purely in `.aira` syntax using built-in standard modules.
- **Live Market Tracking:** Connects to the CoinGecko REST API to fetch real-time prices for Bitcoin (`BTC`) and Ethereum (`ETH`).
- **Multi-Currency Conversion:** Displays instant market rates in both Indian Rupees (`INR`) and US Dollars (`USD`).
- **Automated Persistent Logging:** Records every price query with an exact system timestamp into `price_history.txt`.
- **Interactive CLI Menu:** Clean, user-friendly terminal interface with built-in log viewing.

---

## 🛠️ AiraLang Standard Modules Used

This application leverages the core standard library of **AiraLang**:
- `import "http";` — Native HTTP client used to send `GET` requests to live APIs.
- `import "json";` — Built-in JSON parser for extracting structured market values.
- `import "file";` — Native File I/O operations (`exists`, `append`, `read`) for local storage.
- `import "time";` — System clock integration for accurate log timestamps.

---

## 🚀 How to Run

### Prerequisites
- **AiraLang Compiler / Runtime** installed on your machine.

### Execution
1. Clone this repository:
   ```bash
   git clone https://github.com
   cd airacoin-cli
