# notSafe — Password Audit & Breach Intelligence 🛡️

> **TL;DR (FR)** : Plateforme d'audit de sécurité des mots de passe et de détection de fuites de données implémentant le protocole **k-anonymat**. Conçue avec un backend **Python / Flask (RESTX, JWT, Rate Limiting)** et une interface moderne, elle permet de vérifier si un mot de passe a été compromis sans jamais envoyer le mot de passe en clair ni son empreinte complète sur le réseau. Orchestration complète via **Docker & Docker Compose**.

A privacy-preserving security platform that audits password strength and monitors credential breaches using cryptographic **k-anonymity protocols**.

---

## 🔒 The k-Anonymity Privacy Model

When verifying passwords, traditional lookup models expose credentials over the wire. **notSafe** adheres to strict k-anonymity:

```text
User Password: "Password123"
      │
      ▼ (SHA-1 / SHA-256)
Full Hash:  CBFDAC6008F9CAB4083784CBD1874F76618D2A97
            └──┬──┘ └──────────────────┬─────────────────┘
         Prefix (5 chars)        Suffix (Remaining chars)
               │                               │
               ▼                               │
    Sent to Server / API                       │
  "GET /range/CBFDA"                           │
               │                               │
               ▼                               ▼
    Server returns list of            Client locally checks
    all matching suffixes             if suffix is in list
                                      (Zero Plaintext Leakage)
```

1. The client hashes the password locally.
2. Only the first **5 characters** (prefix) are transmitted to the server.
3. The server returns a list of candidate suffixes that match the prefix.
4. The client matches the remainder locally. **The full hash and plaintext never leave the client.**

---

## ⚡ Key Highlights

- **RESTful API with Swagger/OpenAPI**: Fully documented endpoints powered by `Flask-RESTX`.
- **Defensive API Hardening**: IP rate-limiting (`Flask-Limiter`), secure password hashing (`Bcrypt`), and JWT token authentication.
- **High-Performance Caching**: In-memory caching (`Flask-Caching`) for high-throughput range requests.
- **Containerized Architecture**: Multi-container setup with MongoDB, Flask Backend, and React Frontend managed through Docker Compose.
- **Automated Test Coverage**: Comprehensive integration and unit tests using `pytest`.

---

## 🛠 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend Framework** | Python 3, Flask, Flask-RESTX |
| **Security & Auth** | Flask-Bcrypt, PyJWT, Flask-Limiter |
| **Databases & Cache** | MongoDB (PyMongo), SQLAlchemy, Flask-Caching |
| **DevOps & Containers** | Docker, Docker Compose |
| **Testing** | Pytest |

---

## 🚀 Quick Start

### Option A: Running with Docker Compose (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/IgorLuna10/notSafe.git
   cd notSafe
   ```

2. **Launch all containers:**
   ```bash
   docker compose up --build
   ```
   - Frontend: `http://localhost:3000`
   - Backend & Swagger UI: `http://localhost:5001`

### Option B: Local Backend Development

1. **Navigate to backend and configure environment:**
   ```bash
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   cp .env.example .env
   ```

2. **Run tests:**
   ```bash
   pytest
   ```

3. **Start the API:**
   ```bash
   python run.py
   ```

---

## 💡 What I Learned

- **Cryptographic Privacy Protocols**: Implemented zero-knowledge and k-anonymity validation to audit credentials safely without exposing user secrets.
- **API Defense & Abuse Prevention**: Engineered multi-tiered rate limiting, JWT lifecycle management, and request validation to mitigate brute-force vector attacks.
- **Microservice Orchestration**: Managed multi-service container networking and volume persistence across MongoDB and Flask services with Docker Compose.
