
<h1 align="center">Samyak Narnaware</h1>
<h3 align="center">Software Engineer · Smart Contract Engineer · Mumbai, India</h3>

<p align="center">
  <a href="https://github.com/Sammmmx">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1200&color=1F3A5F&center=true&vCenter=true&width=560&lines=Building+REST+APIs+in+Go;Writing+and+breaking+smart+contracts;Test+first.+Ship+small.+Read+the+errors." alt="Typing animation" />
  </a>
</p>

<p align="center">
Software Engineer working with Go, Python, Java, and PostgreSQL, with a second track in EVM exploit research and secure protocol development. I enjoy building layered systems, designing small interfaces, and writing tests that run independently of external dependencies.
</p>

---

## Go Backend Development

| Project | Description | Stack |
|---|---|---|
| **[Job Application Tracker](https://github.com/Sammmmx/<your-repo-name>)** | REST API for managing job applications with CRUD operations, filtering, pagination, validation, and structured JSON error handling. Uses a layered handler → service → repository architecture, parameterized SQL queries, versioned migrations, and PostgreSQL integration tests. | Go · PostgreSQL · Docker · GitHub Actions |
| **Go REST API Practice** | HTTP handlers and routing for user CRUD, JSON request/response handling, path-parameter parsing, and PostgreSQL integration. | Go · PostgreSQL |

**Job Application Tracker highlights:**
- CRUD operations, including PUT and PATCH.
- Filtering by company, role, status, job type, and date range.
- Pagination and database query optimization.
- Input validation, parameterized SQL, and request size limits.
- Middleware for logging, panic recovery, and graceful shutdown.
- Versioned database migrations and Docker Compose setup.
- Unit tests, HTTP handler tests, and PostgreSQL integration tests, with approximately 90% test coverage.
- GitHub Actions CI pipeline with formatting, vetting, building, tests, and race detection.

**How I build backends:** Keep each layer responsible for one thing, let the repository own SQL, and use interfaces and fake repositories to test business logic without requiring a live database.

---

## Security Research

- Exploited 30+ Ethernaut levels — multi-contract attack chains covering Reentrancy, Storage Collision, Delegatecall, TX Origin Phishing, and more. Each level documented with root-cause analysis and exploit contracts.  
  → [Ethernaut-Exploits](https://github.com/Sammmmx/Ethernaut-Exploits)

- Participated in the **Aave Labs v4 Open Bounty** on Sherlock, exploring smart contract security vulnerabilities.

- Contributed production-grade contracts to **w3-kit/contracts** — an open-source EVM template library with Slither static analysis and 60+ unit tests.

---

## Smart Contract Engineering

| Project | Description | Tests |
|---|---|---:|
| **MultiSig Wallet** | M-of-N consensus protocol, 5 transaction types, strict access controls. | 61 |
| **Nexus Auctions** | Decentralized auction protocol with front-running prevention. | 42 |
| **Artemis Staking** | ERC-20 staking with invariant testing and secure reward accounting. | 39 |
| **Subscription Protocol** | Recurring merchant payments with pause/resume and auto-renewal. | — |

**140+ tests** across MultiSig Wallet, Nexus Auctions, and Artemis Staking.

---

## Python Development

### Bank Account System

An object-oriented banking system demonstrating inheritance, abstraction, polymorphism, and composition.

- Abstract Account base class with SavingsAccount and CheckingAccount implementations.
- Interest calculation, withdrawal limits, overdraft limits, and monthly fees.
- Decimal-based monetary calculations with precision validation and rounding.
- Atomic transfers with all-or-nothing behavior.
- Custom exception hierarchy for banking errors.
- Encapsulated balances and transaction statements.
- Composition using Bank, Customer, Account, and Transaction classes.

---

## Blockchain & Cairo Development

- **Rust Execution Layer** — PoW blockchain from scratch. Merkle/State roots, Ed25519 signatures, difficulty adjustment, mempool, and transaction pipeline.

- **Cairo/Starknet** — Implementing contract primitives, progressing towards Starknet testnet deployment.

---

## AI & Development Tools

- **AI-assisted development:** Google Antigravity, Cursor, GitHub Copilot, and Claude Code.
- **LLM tools:** ChatGPT, Claude, and Gemini.
- **Integration:** Working with LLM APIs from code and applying prompt engineering techniques to development workflows.

---

## Tech Stack

<p align="center">

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Cairo](https://img.shields.io/badge/Cairo-FF6B35?style=for-the-badge)
![Hardhat](https://img.shields.io/badge/Hardhat-F7DF1E?style=for-the-badge&logoColor=black)
![Foundry](https://img.shields.io/badge/Foundry-000000?style=for-the-badge)
![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-4E5EE4?style=for-the-badge&logo=openzeppelin&logoColor=white)
![Slither](https://img.shields.io/badge/Slither-Static%20Analysis-red?style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

</p>

---

## Currently

- 🔧 Extending the Job Application Tracker with more endpoints and better test coverage.
- 🧪 Improving backend testing practices, including HTTP handler and integration testing.
- 🔍 Exploring smart contract security and vulnerability research.

---

## Education

- MCA — Amity University (2024–2026)
- BA — Mumbai University IDOL (2020–2023)

## Certifications

- Programming with Google Go Specialization — Coursera, University of California, Irvine
- Google AI Fundamentals — Google
- Ethereum Blockchain Developer Bootcamp — Udemy
- Blockchain A-Z — SuperDataScience x Udemy

---

## GitHub Stats

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Sammmmx&show_icons=true&hide_border=true&theme=default" alt="GitHub stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sammmmx&layout=compact&hide_border=true" alt="Top languages" />
</p>

---

## Get in Touch

<p align="center">
  <a href="mailto:sammynarnaware@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/<your-linkedin>"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<p align="center">
Open to Go backend internships and junior software engineering roles, as well as smart contract security opportunities.
</p>
