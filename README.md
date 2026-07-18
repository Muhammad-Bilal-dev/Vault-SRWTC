# 🔒 Vault Security Gate (Vault-SRWTC)

A secure portal and validation layer designed to protect access to the **SRWTC Gymnastics scoring database** and spectator leaderboard. 

This repository provides authentication validation, route protection, and security middleware to prevent unauthorized scoring entries or edits.

---

## ✨ Key Features

- **🔐 Route Protection**: Validates active judge sessions and session variables before rendering database entries.
- **🛡️ Secure Gateway**: Implements a modular PHP validation gateway (`protect.php`) to block unauthenticated requests.
- **💼 Modular Design**: Built as a plug-and-play security layer for gymnastics scoring apparatus portals.

---

## 🛠️ Tech Stack

- **Core Engine**: Native PHP 8.x
- **Security**: Custom Session Handling & Validation
