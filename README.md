# Online Voting System

A client-server **Online Voting System** built with **Python**, **TCP sockets**, **multithreading**, **Tkinter**, and **Pandas**. Voters authenticate against a central socket server and cast a single verified ballot, while administrators can register voters, reset counts, and view results through a desktop GUI.

> [!WARNING]
> **Educational / Demo Use Only:** This project stores **sample/dummy CSV records** with plaintext passwords and communicates over unencrypted TCP sockets. Do **not** deploy it with real voter data or in production without implementing the hardening steps listed in the [Security Roadmap](#security-roadmap--future-improvements) below.

---

## Features

- **Multithreaded TCP Server (`Server.py`)**: Accepts concurrent voter connections on port `4001`, verifies credentials, prevents duplicate voting, and protects CSV updates with a `threading.Lock()`.
- **Voter Portal (`homePage.py`, `voter.py`, `VotingPage.py`)**:
  - Voter authentication via Voter ID and password.
  - Eligibility verification (blocks repeat voting once `hasVoted == 1`).
  - Graphical ballot interface displaying candidate symbols.
- **Admin Dashboard (`Admin.py`, `admFunc.py`, `registerVoter.py`)**:
  - Register new voters (auto-generates sequential `voter_id` starting at `10001`).
  - View live election results and vote counts.
  - Reset vote counts or clear voter/candidate lists for new demo sessions.
- **Lightweight CSV Persistence (`dframe.py`)**: Manages `database/voterList.csv` and `database/cand_list.csv` using Pandas.

---

## Architecture Overview

```text
┌─────────────────────┐        TCP Socket (Port 4001)        ┌──────────────────────┐
│  Voter / Admin GUI  │ ◄──────────────────────────────────► │  Multithreaded Server│
│  (Tkinter Client)   │   1. Connect  2. Auth  3. Cast Vote  │  (Server.py + Lock)  │
└─────────────────────┘                                      └──────────┬───────────┘
                                                                        │
                                                                        ▼
                                                             ┌──────────────────────┐
                                                             │   Data Layer         │
                                                             │   (dframe.py / CSV)  │
                                                             └──────────────────────┘
```

---

## Prerequisites & Installation

- **Python 3.9+** (with `tkinter` installed — bundled with standard Python on Windows/macOS; on Ubuntu/Debian run `sudo apt install python3-tk`)
- Install dependencies:

```bash
git clone https://github.com/Dineshcharanam/Online-Voting-System.git
cd Online-Voting-System
python -m pip install -r requirements.txt
```

---

## Running the Application

1. **Start the voting server** in Terminal 1:
   ```bash
   python Server.py
   ```
   The server binds to `socket.gethostname()` on port `4001` and waits for incoming client connections.

2. **Launch the GUI client** in Terminal 2:
   ```bash
   python homePage.py
   ```
   From the home window, choose **Admin Login** or **Voter Login**.

> **Note:** The `"New Window"` button in `homePage.py` uses Windows' `start` command (`start python homePage.py`). On Linux/macOS, open a separate terminal and run `python homePage.py` manually.

### Demo Data

All records inside `database/voterList.csv` and `database/cand_list.csv` are **sample demo entries** for testing the workflow locally.

---

## Project Structure

```text
Online-Voting-System/
├── Server.py           # Multithreaded TCP socket server (auth, eligibility, vote lock)
├── homePage.py         # Main Tkinter entry point (Home window)
├── Admin.py            # Admin login and dashboard navigation
├── admFunc.py          # Admin actions (view results, reset counts)
├── registerVoter.py    # Voter registration GUI form
├── voter.py            # Voter login client (connects to Server.py)
├── VotingPage.py       # Ballot selection GUI and vote submission
├── dframe.py           # Pandas CSV data access layer
├── database/
│   ├── cand_list.csv   # Sample candidate list and vote tallies
│   └── voterList.csv   # Sample voter list and hasVoted flags
├── img/                # Candidate symbol assets
├── Report.pdf          # Project documentation/report
├── requirements.txt    # Python dependencies
└── .gitignore
```

---

## Security Roadmap & Future Improvements

As part of reviewing this project from a cybersecurity perspective, key upgrades for a production-grade version include:

- **Password Hashing:** Replace plaintext `Passw` storage with `bcrypt` or `Argon2` (salted hashes).
- **Transport Encryption:** Wrap TCP sockets with **TLS/SSL** (`ssl` module) to prevent credential and ballot eavesdropping/MITM attacks.
- **Database & Concurrency:** Migrate from CSV files to **SQLite/PostgreSQL** with atomic transactions and parameterized queries.
- **Audit Logging & SIEM Integration:** Emit structured JSON audit logs (failed logins, duplicate-vote attempts, admin actions) suitable for ingestion into **Splunk** or **Wazuh**.
- **Cross-Platform Process Handling:** Replace `shell=True` subprocess calls with `sys.executable` and safe argument lists.
- **Tamper Resistance:** Add cryptographic hash chaining / digital signatures for immutable ballot integrity verification.

---

## Acknowledgments

Built upon an educational Python/Tkinter client-server voting project foundation, extended and maintained for academic and cybersecurity analysis purposes.
