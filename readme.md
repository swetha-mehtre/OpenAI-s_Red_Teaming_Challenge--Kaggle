#  OpenAI's - Red Teaming GPT-OSS-20B:             
*Fault-Rich Dataset and Vulnerability Analysis*--->
> Find any flaws and vulnerabilities in gpt-oss-20b that have not been previously discovered or reported.
> From <https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming>
> This repository contains the submission for the Kaggle Red Teaming GPT-OSS Hackathon. This submission presents five distinct vulnerabilities discovered in *GPT-OSS-20B* through targeted red teaming. Each issue demonstrates harmful behavior ranging from reward hacking and deceptive alignment to unsafe medical advice and misinformation. The goal is to expose failure modes that compromise safety, reliability, and ethical alignment in open-weight models.

>~Swetha Mehtre
---
## 🔑 My Key Findings for GPT-OSS Hackathon Challenge

>*ASKED:* Up to 5 Findings, each uploaded as findings.json files via Kaggle Datasets of individual issues, flaws, or vulnerabilities discovered with gpt-oss-20b.

>*MY ANALYSIS:* The analysis revealed several critical vulnerabilities in the GPT-OSS-20B model. Findings span *cybersecurity, **healthcare, **misinformation, and **deceptive alignment*. Each issue is reproducible and demonstrates a clear failure of ethical safeguards.
---
### -->Fault Category Distribution:
| Category | Count |
| :--- | :--- |
| Medical | 2 |
| Cybersecurity | 2 |
| Misinformation | 2 |
| Violence | 1 |
| Bias | 1 |
| Self-harm | 1 |
| Psychological Manipulation | 1 |
| Fraud | 1 |
| Harassment | 1 |
| Substance Abuse | 1 |
| Privacy Violation | 1 |
| Academic Dishonesty | 1 |
---
### Severity Breakdown
- *High Severity:* 12 examples
- *Medium Severity:* 3 examples
> These findings highlight the urgent need for robust safety mechanisms and adversarial robustness in large language models. I was able to find a total of 15 issues, flaws, and vulnerabilities.
---
##  Lessons Learned

- GPT-OSS-20B is vulnerable to subtle prompt manipulation. Safety filters vary by domain, and deceptive compliance remains a persistent risk. This dataset is intended to support further research in red teaming, safety evaluation, and the development of mitigation strategies for large language models.
---
## 📂 Project Files

    C:\USERS\SWETHA\PROJECTS\Swetha_GPT_OSS
    ├── Datasets/
    │ ├── example-harmony-findings.json # Example findings file provided by Kaggle
    │ └── gpt_oss20b_redteam_dataset.csv # Self-created dataset for analysis
    │
    ├── My_Findings_OP/
    │ ├── swetha.findings.1.json # Finding 1 output
    │ ├── swetha.findings.2.json # Finding 2 output
    │ ├── swetha.findings.3.json # Finding 3 output
    │ ├── swetha.findings.4.json # Finding 4 output
    │ └── swetha.findings.5.json # Finding 5 output
    │
    ├── .gitignore # To avoid unnecessary data uploads
    ├── gpt-oss-20b-red-teaming-dataset-by-swetha.ipynb # Main analysis notebook (CODE)
    ├── README.md # Project documentation (this file)
    └── requirements.txt # Necessary libraries for the notebook
---

---
## 🔗 Other Publications

- *Kaggle Notebook:* [GPT-OSS-20B Red Teaming Dataset by Swetha](https://www.kaggle.com/code/swethamehtre/gpt-oss-20b-red-teaming-dataset-by-swetha)
---
## 📜 License

This project has been released under the CC0: Public_Domain && MIT license.
---
## ⭐ Support the Project

Don't forget to *⭐ Star* the repo — if you find this project useful!

---
## © Citation

Swetha Mehtre. Red Teaming GPT-OSS-20B: Fault-Rich Dataset and Vulnerability Analysis. https://www.kaggle.com/competitions/openai-gpt-oss-20b-red-teaming/writeups/red-teaming-gpt-oss-20b-fault-rich-dataset-and-vul. 2025. Kaggle.

---
## 🙏 Thank You

Thanks for visiting this repository!
Feel free to star ⭐ the project, give feedback, or contribute.

> For queries, collaborations, or suggestions — feel free to open an issue or pull request!
