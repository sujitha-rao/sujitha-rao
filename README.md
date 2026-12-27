# Hi, I'm Sujitha Suresh Rao

**Senior software engineer (Java, AWS, SAP), now building AI agents and RAG systems, and measuring whether they work.**

From 2015 to 2024 I built enterprise software at SAP Concur, SAP SuccessFactors and Unisys, including an AWS pipeline that ingests over 2 million records an hour. I'm now a part-time MS Computer Science student at Georgia Tech, based in Atlanta and open to new roles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/sujitha-rao/)
[![Portfolio](https://img.shields.io/badge/Portfolio-2B7A68?style=flat-square)](https://sujitha-rao.github.io/Portfolio/)
[![Email](https://img.shields.io/badge/Email-C5221F?style=flat-square)](mailto:sujitharao93@gmail.com)
[![Credly](https://img.shields.io/badge/Certifications-B34700?style=flat-square)](https://www.credly.com/users/sujitha-suresh-rao)
[![LeetCode](https://img.shields.io/badge/LeetCode-555555?style=flat-square)](https://leetcode.com/u/sujitharao93/)

## Featured project: Nora Knows

[![Someone asks Nora how to get a ride to the doctor. Her answer appears with numbered markers, and the matching sentences are highlighted in the handbook beside it.](https://raw.githubusercontent.com/sujitha-rao/Nora-Knows/main/docs/images/ask.gif)](https://github.com/sujitha-rao/Nora-Knows)

**[Nora Knows](https://github.com/sujitha-rao/Nora-Knows)** answers questions about complex PDFs by text, voice or camera, and highlights the exact line behind each answer.

- **Checked quotes:** code confirms that every quote exists in the document, and a second model checks each sentence against its quote.
- **Tested on real model calls:** 15 of 15 unseen questions answered correctly, and 27 of 27 unanswerable ones declined. These are small samples, and the [test report](https://github.com/sujitha-rao/Nora-Knows/blob/main/docs/test-report.md) lists every failure.
- **Backed by 800+ automated tests:** unit, integration and browser tests.

`Python` `FastAPI` `LangGraph` `React` `TypeScript` `OpenAI` `MCP` `Docker`

## More AI projects

| Project | What it does | Built with |
|---|---|---|
| **[RAG-Eval](https://github.com/sujitha-rao/RAG-Eval)** | Measures how chunking, search method and reranking change RAG quality and speed. On climate reports, plain keyword search matched or beat vector search and reranking ([experiments](https://github.com/sujitha-rao/RAG-Eval/blob/HEAD/EXPERIMENTS.md)). | Python, Claude, Chroma, BM25 |
| **[Finn, airport lost and found](https://github.com/sujitha-rao/lost-found-demo)** | Chat agent that finds a lost item, verifies the owner and books a pickup. Prototype with sample data. [Live demo](https://sujitha-rao.github.io/lost-found-demo/) | Retell AI, Apps Script, Cal.com |
| **Issue-to-PR software factory** | Turns a labelled GitHub issue into a pull request written by a coding agent in a sandbox, then reviewed by CodeRabbit and a human. [Sample PR](https://github.com/sujitha-rao/Boarding-Pass-ReImagined/pull/13) | GitHub Actions, Claude Code, Gemini CLI, Upstash Box |
| **Multi-agent assistant with RAG** | A supervisor agent routes questions to specialists for email validation, web search and policy Q&A. [Notebook](https://colab.research.google.com/drive/1hGo34Du2HsN2XgvPEtTs7B4Uwakk5s1m?usp=sharing) | LangChain, LlamaIndex, Claude, LangSmith |
| **[Router and planning agents](https://github.com/sujitha-rao/Agentic-AI-Router-and-Planning-Agents)** | Course project adapted to Claude. Fixes based on error analysis raised routing accuracy from 70% to 80% (30 cases) and retrieval recall from 54% to 76% (22 cases). | Claude, BM25, Arize Phoenix |

<details>
<summary><b>Georgia Tech data and design projects</b></summary>
<br>

- **[Enron market manipulation](https://github.com/sujitha-rao/Enron-market-manipulation)** (team of four): a 15-stage NLP pipeline that narrows 843,222 emails to 6 candidates, checked against FERC and DOJ records.
- **[Boarding Pass Reimagined](https://github.com/sujitha-rao/Boarding-Pass-ReImagined)**: a boarding pass that adapts to each stage of the airport, shaped by three user surveys. [Live prototype](https://sujitha-rao.github.io/Boarding-Pass-ReImagined/)
- **[Wikipedia toxicity analysis](https://github.com/sujitha-rao/Wikipedia-Toxicity-Analysis)**: how toxicity scores relate to identity mentions in 76,000 comments.
- **[Instagram ad-targeting audit](https://github.com/sujitha-rao/Instagram-Data-Profile)**: how well 323 matched advertisers fit one real profile.

</details>

## Experience

| Company | Dates | Highlights |
|---|---|---|
| **SAP Concur** | Aug 2022 – May 2024 | Reworked an AWS data pipeline to ingest 2M+ records an hour and improved subscription reliability by 40%. Deployed microservices with Docker, Kubernetes and Helm. |
| **SAP SuccessFactors** | Mar 2020 – Jul 2022 | Extended Employee Central (payments, address validation, documents) on SAP BTP and S/4HANA using REST and OData APIs. |
| **Unisys** | Jul 2015 – Mar 2020 | Cut production defects by 35% with JUnit and Mockito test frameworks. Led the OpenJDK integration and SSL certificate validation work. |

## Skills

| Area | Tools |
|---|---|
| **Languages** | Java, Python, TypeScript, JavaScript, C++ |
| **AI** | Claude, OpenAI, LangGraph, LangChain, LlamaIndex, CrewAI, MCP, LangSmith, Arize Phoenix |
| **Backend and data** | Spring Boot, FastAPI, Kafka, Camel, Spark, MySQL, DynamoDB, SAP HANA |
| **Cloud and DevOps** | AWS, Kubernetes, Docker, Helm, Terraform, GitHub Actions, Jenkins |
| **SAP** | BTP, Cloud Foundry, Integration Suite, S/4HANA, SuccessFactors |

## Education and recognition

- **MS Computer Science**, Georgia Tech, expected Fall 2027
- **BTech Computer Science**, Govt. Model Engineering College, India, GPA 3.9/4.0
- **Certifications:** SAP Certified Solution Architect – SAP BTP (2026), IBM Certified AI Developer (2025), PagerDuty DevOps Professional (2025), DeepLearning.AI Gen AI for Software Development (2025)
- **Awards:** Georgia Tech Spring 2026 Project Showcase winner, SAP Quarterly Thank Award (2022), SAP Covid Recognition (2021), Unisys Silver Recognition (2020), Unisys Unilight UStall winner (2019)
