# n8n Automation Suite 🚀

A diverse collection of powerful n8n workflows designed for security research, business intelligence, and automated analysis.

## 📂 Workflow Categories

### 🛡️ Security & Bug Bounty
*   **Bug Bounty Hunter**: Automated credential leak detection across GitHub and GitLab. Uses AI (Groq/Llama 3) for triage and real-time Telegram alerts.
*   **Bug Bounty**: General reconnaissance and automation tools for security researchers.

### 💼 Business & Industrial Analysis
*   **1501 Sanayi Ar-Ge Destekleme Programı**: Workflow for monitoring and analyzing industrial R&D support programs.
*   **KOBİ**: Tools focused on SME (Small and Medium-sized Enterprises) support and analytics.
*   **Haftalık Analiz**: Automated weekly reporting and data synthesis.

### 🤖 AI & Communication
*   **AI Analiz**: Generic AI-driven data processing and analysis workflows.
*   **Telegram Integration**: Centralized bot logic for multi-workflow notifications and commands.

---

## 🛠️ Setup & Prerequisites

### Prerequisites
1.  **n8n instance**: Self-hosted or Cloud.
2.  **API Keys**:
    *   **GitHub/GitLab**: For OSINT/Leak hunting.
    *   **Groq API**: For Llama 3 analysis.
    *   **Supabase**: For database persistence.
    *   **Telegram**: Bot API token for notifications.

### Getting Started
1.  Download the desired `.json` file from this repository.
2.  In n8n, go to **Workflows** -> **Import from File**.
3.  Configure your credentials in the imported nodes.
4.  For the **Bug Bounty Hunter** suite, run the `create_leaks(database_schema).sql` in your Supabase SQL Editor.

---

## ⚖️ Legal Disclaimer
This repository is for educational and ethical security research purposes only. The user is responsible for ensuring compliance with local laws and the Terms of Service of any platforms targeted by these workflows. Use only on systems/data you are authorized to test.

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
