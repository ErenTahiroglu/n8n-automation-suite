# n8n Automation Suite 🚀

A diverse collection of powerful n8n workflows designed for security research, business intelligence, and automated analysis.

## 📂 Project Structure

### 🛡️ [Security](Security/)

* [Bug-Bounty-Hunter](Security/Bug-Bounty-Hunter/):
  * `Workflow.json`: AI-powered credential leak detection.
  * `Database_Schema.sql`: Supabase table setup.
  * `Sample_Leaks.json`: Example detection data.
  * `Legacy_Workflow.json`: Previous version of the hunter tool.
* [General_Bug_Bounty.json](Security/General_Bug_Bounty.json): Reconnaissance and generic bug bounty tools.

### 💼 [Business](Business/)

* [Sanayi_AR-GE_1501.json](Business/Sanayi_AR-GE_1501.json): Monitoring for industrial R&D support programs.
* [Kobi_Destek_Programi.json](Business/Kobi_Destek_Programi.json): SME support and analytics.
* [Haftalik_Analiz.json](Business/Haftalik_Analiz.json): Weekly reporting and synthesis.

### 🤖 [AI-Analiz](AI-Analiz/)

* [Genel_AI_Analiz.json](AI-Analiz/Genel_AI_Analiz.json): Multi-purpose AI data processing.

### 💬 [Communication](Communication/)

* [Telegram_Bot_Integration.json](Communication/Telegram_Bot_Integration.json): Centralized bot logic for notifications.

---

## 🛠️ Setup & Prerequisites

### Prerequisites

1. **n8n instance**: Self-hosted or Cloud.
2. **API Keys**:
   * **GitHub/GitLab**: For OSINT/Leak hunting.
   * **Groq API**: For Llama 3 analysis.
   * **Supabase**: For database persistence.
   * **Telegram**: Bot API token for notifications.

### Getting Started

1. Navigate to the desired category folder.
2. In n8n, go to **Workflows** -> **Import from File** and select the `.json`.
3. Configure your credentials in the imported nodes.
4. For the **Bug Bounty Hunter** suite, run the `Database_Schema.sql` in your Supabase SQL Editor.

---

## ⚖️ Legal Disclaimer

This repository is for educational and ethical security research purposes only. The user is responsible for ensuring compliance with local laws and the Terms of Service of any platforms targeted by these workflows. Use only on systems/data you are authorized to test.

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
