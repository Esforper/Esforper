<!-- Generated from templates/README.tmpl.md by scripts/render-readme.mjs. Do not edit directly. -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/boot-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/boot-light.svg">
    <img alt="Ömer Faruk Dolanbay — agent runtime" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/boot-light.svg" width="880">
  </picture>
</p>

<p align="center"><em>AI Engineer in Istanbul. I build LLM workflows, agents and RAG systems, mostly in Python.</em></p>

<p align="center">
  <a href="https://www.linkedin.com/in/omer-faruk-dolanbay/">LinkedIn</a>&nbsp; · &nbsp;<a href="mailto:dolanbayomerfaruk@gmail.com">Email</a>
</p>

<p align="center">
  <a href="#about"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-orchestrator-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-orchestrator-light.svg"><img alt="orchestrator — about me" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-orchestrator-light.svg" width="156"></picture></a>
  <a href="#experience"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-researcher-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-researcher-light.svg"><img alt="researcher — where I have worked" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-researcher-light.svg" width="156"></picture></a>
  <a href="#projects"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-builder-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-builder-light.svg"><img alt="builder — things I have built" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-builder-light.svg" width="156"></picture></a>
  <a href="#activity-and-stack"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-analyst-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-analyst-light.svg"><img alt="analyst — commit activity and stack" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-analyst-light.svg" width="156"></picture></a>
  <a href="#other-repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-archivist-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-archivist-light.svg"><img alt="archivist — other repositories" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/agent-archivist-light.svg" width="156"></picture></a>
</p>

---

## About

I'm an AI Engineer and a 2026 Computer Engineering graduate of Istanbul Health and Technology University, where I ranked first in my faculty and department (GPA 3.88/4.00).

I care less about getting a model to run once than about making it reliable inside a real product: clear steps, fixed output formats, checks on what the model says, and a cost that makes sense.

## Experience

**AI Engineer, [Assistemia](https://www.assistemia.com)** (London-based startup, remote, part-time) · Jul 2025 – Nov 2026  
Owned planning and development of 2 of 13 product modules: a Reference Converter and a Hallucination Checker for academic papers. Built their multi-step LLM workflows with input routing, iterative loops and LLM-as-a-judge checks, and cut the Reference Converter's LLM cost per document by about 40%.

**Data Engineer Intern, Digiturk** · Jun – Jul 2025  
Worked on Airflow and dbt pipelines and built machine learning models to predict customer churn.

**Competitions**  
4th in Türkiye, TEKNOFEST 2026 Quantum Technologies (Hardware) · 1st place, Save the Future 2026 Ideathon · Finalist, Anadolu Agency Media Technologies Hackathon · Semi-finalist in three TEKNOFEST 2026 AI contests

## Projects

<table>
<tr>
<td width="50%" valign="top">

#### [Offline RAG Assistant](https://github.com/Esforper/foundry-local-agentic-rag)

Answers questions about university regulations in Turkish, with cited sources, fully offline. Small local models kept getting stuck in loops, so I kept the flow short: hybrid search (dense + BM25), a hard limit on tool calls, a check for repeated output with one retry, and a grounding check on the answer.

`RAG` `LangGraph` `Foundry Local` `Streamlit` · <sub>Python</sub>

</td>
<td width="50%" valign="top">

#### Department Head's Assistant

Graduation project. A multi-agent system that takes routine work off a university department head, from internships and Erasmus to accreditation. A planner splits each question, a router sends the parts to module agents that work in parallel, and a critic checks the evidence before an answer is written. Includes RAG over official documents, LLM-as-a-judge checks and RAGAS evaluation.

`multi-agent` `RAG` `FastAPI` `ChromaDB` `Docker` · <sub>Python, TypeScript · private repo</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### RITSUM

My personal assistant on Telegram. A manager agent calls calendar and project specialists as tools to plan my day, keep notes and lists, and set reminders. Memory lives in Markdown files with hybrid search on top, and loop guards and tool budgets keep long runs under control.

`agents` `MCP` `LanceDB` `Google Calendar API` · <sub>Python · private repo</sub>

</td>
<td width="50%" valign="top">

#### [AA Next](https://github.com/Esforper/AA-Next)

Gamified news app that turns Anadolu Agency stories into short reels read aloud with text-to-speech. The feed learns from what each reader watches, and two players can compete in a live news quiz. Hackathon finalist; I led the team and built the backend.

`Flutter` `FastAPI` `React` `OpenAI TTS` · <sub>Dart, Python, TypeScript</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Turkish NER Text Anonymizer](https://github.com/Esforper/Turkish-NER-Text-Anonymizer)

Course project, built as a team of three. A fine-tuned Turkish BERT finds nine entity types in text and swaps them for fake values, so messages can go to an AI model without the real data. Trained on WikiNER plus synthetic data, with six transformer models compared.

`BERT` `NER` `Hugging Face` · <sub>Jupyter Notebook</sub>

</td>
<td width="50%" valign="top">

#### [Claude Usage Bar](https://github.com/Esforper/claude-usage-bar)

Windows 11 tray app that shows live Claude usage inside the taskbar and switches between accounts. Released with CI builds and checksums.

`PySide6` `Windows` `GitHub Actions` · <sub>Python</sub>

</td>
</tr>
</table>

## Activity and stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/workload-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/workload-light.svg">
    <img alt="Daily contribution workload" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/workload-light.svg" width="880">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Esforper/Esforper/runtime/snake-light.svg">
    <img alt="Contribution graph, being eaten" src="https://raw.githubusercontent.com/Esforper/Esforper/runtime/snake-light.svg" width="880">
  </picture>
</p>

**LLM & agents** &nbsp; `LangGraph` `LangChain` `RAG` `MCP` `OpenAI API` `Gemini API` `Ollama` `Foundry Local`  
**ML & NLP** &nbsp; `PyTorch` `Hugging Face Transformers` `BERT fine-tuning` `NER` `scikit-learn` `RAGAS`  
**backend** &nbsp; `Python` `FastAPI` `C# / ASP.NET Core` `Docker` `GitHub Actions` `Pytest`  
**data** &nbsp; `SQL` `PostgreSQL / pgvector` `MongoDB` `ChromaDB` `Airflow` `dbt`  
**client** &nbsp; `React` `Flutter`

## Other repositories

<details>
<summary><code>▸ 16 more repositories</code></summary>

<br>

| repository | language | description | last push |
| --- | --- | --- | --- |
| [ScheduleProjectAlgorithmTest-Python-](https://github.com/Esforper/ScheduleProjectAlgorithmTest-Python-) | `HTML` | Pythonda, uygulamada kullanılacak algoritmalar ve yapılar için temel bir yapı oluşturulması ve test ortamı olması amaçlanmıştır. | 2025-09 |
| [Rating-Based-DAG-System-Airflow-PostgreSQL-](https://github.com/Esforper/Rating-Based-DAG-System-Airflow-PostgreSQL-) | `Python` | — | 2025-07 |
| [Yetenek-Pusulas-Platform](https://github.com/Esforper/Yetenek-Pusulas-Platform) | `C#` | — | 2025-06 |
| [GOODFLUENCE-](https://github.com/Esforper/GOODFLUENCE-) | `HTML` | — | 2025-05 |
| [Verilog-IAS-Architecture](https://github.com/Esforper/Verilog-IAS-Architecture) | `Verilog` | — | 2025-01 |
| [Spotify-DB-project](https://github.com/Esforper/Spotify-DB-project) | `HTML` | — | 2025-01 |
| [Auto-Article-Summarizer](https://github.com/Esforper/Auto-Article-Summarizer) | `Python` | — | 2024-09 |
| [WordGuessingGame](https://github.com/Esforper/WordGuessingGame) | `Python` | — | 2024-09 |
| [WordPredictorChat](https://github.com/Esforper/WordPredictorChat) | `Python` | — | 2024-09 |
| [SchedularApp](https://github.com/Esforper/SchedularApp) | `C#` | — | 2024-05 |
| [long-way-for-hello-world](https://github.com/Esforper/long-way-for-hello-world) | `C` | — | 2024-02 |
| [AcademicStaff-information-web-scraping-selenium](https://github.com/Esforper/AcademicStaff-information-web-scraping-selenium) | `Python` | — | 2024-02 |
| [AdamAsmaca](https://github.com/Esforper/AdamAsmaca) | `Java` | — | 2024-02 |
| [OpenAI-API-Example](https://github.com/Esforper/OpenAI-API-Example) | `Jupyter Notebook` | — | 2024-02 |
| [Project-TaskPulse](https://github.com/Esforper/Project-TaskPulse) | `C#` | — | 2023-12 |
| [SosyalGelisimKulubu-web-design](https://github.com/Esforper/SosyalGelisimKulubu-web-design) | `HTML` | — | 2023-06 |

</details>

---

<p align="center"><sub>runtime rebuilt 2026-12-29 · generated by <code>scripts/render-readme.mjs</code></sub></p>
