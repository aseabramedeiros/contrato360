# Contrato360

**Conversational Question Answering and Agent-Based Business Intelligence for Contract Management**

Contrato360 is a research initiative that explores natural-language interfaces to heterogeneous enterprise data, combining information from contractual documents and relational databases. Originating in the contract management domain, it progressively evolved from conversational question answering to agent-based Business Intelligence (BI) and, subsequently, toward ontology-grounded knowledge construction and decision support.

The experience with Contrato360 was a principal motivation for the doctoral research *Constructing and Exploring Knowledge for Decision Support*: while integrated retrieval and analytics addressed many information needs, complex decisions required explicit representations of domain semantics, decision criteria, and their relationships to evidence.

## Research Evolution

| Year | Research contribution | Focus |
| --- | --- | --- |
| 2024 | Contrato360 — SBBD | Conversational Q&A over contract documents and databases using RAG, Text-to-SQL, and prompt engineering. |
| 2024 | Contrato360 2.0 — KDIR | Dynamic agent orchestration, multi-source retrieval, and visualization. |
| 2025 | IntelliAgent BI — ICSBT | Analytical questions, cross-contract comparisons, performance analysis, and forecasting. |
| 2025 | Public Contract Management — IMIS@ECAI | Public-sector Q&A, agent-based SQL and visualization, and evaluation of direct and indirect questions. |
| 2026 | Semantic-Aware BI — ICSBT | Ontology-enriched formal knowledge models, Semantic Onboarding, and logic-based decision support. |

## Contrato360: From Documents and Databases to Conversational Q&A

The foundational application integrates PDF contracts and data from contract management systems. It combines semantic retrieval over contract clauses, structured queries, contextual prompt generation, and conversational interactions.

<p align="center">
  <img src="assets/contrato360-workflow.png" alt="Contrato360 2.0 workflow: a router coordinates RAG and SQL agents, followed by prompt generation, answer generation, and optional chart generation" width="100%">
</p>
<p align="center"><em>Agent-based methodology — KDIR 2024, Figure 2.</em></p>

The system addresses questions that require identifying relevant contracts, retrieving contractual clauses, accessing administrative data, and retaining context across multiple turns.

### Conversational example

<p align="center">
  <img src="assets/contrato360-qa-en.png" alt="English translation of a four-turn conversation about an ETL support contract, its subject, its manager, and other contracts managed by that person" width="850">
</p>
<p align="center"><em>English translation of the original Portuguese Q&A example — SBBD 2024, Figure 6. Reconstructed layout, not a new application run.</em></p>

A subsequent study in public contract management explored direct and indirect questions over 75 ICT contracts. It identified cases in which the system could answer direct factual questions but had difficulty with indirect semantic relationships. See the [translated public-contract Q&A interface example](assets/public-contract-qa-en.png) from IMIS@ECAI 2025, Figure 3 (abridged transcription of the visible conversation).

## IntelliAgent BI

The next stage extends Q&A into agent-based business intelligence. IntelliAgent coordinates specialized agents for retrieving information from documents and databases, generating analytical insights, and producing visualizations and forecasts.

<p align="center">
  <img src="assets/contract-value-comparison.png" alt="Bar chart comparing the five highest-value contracts in 2023 and 2024" width="100%">
</p>
<p align="center"><em>Cross-year comparison of the five highest-value contracts — ICSBT 2025, Figure 5.</em></p>

The BI research addresses cost analysis, contract performance, risk assessment, compliance, and forecasting. Its evaluation over 75 IT contracts revealed both the potential of agent-based analytics and limitations in more semantically complex tasks.

**[Explore IntelliAgent BI — architecture, examples, and evaluation](intelliagent-bi/README.md)**

## From Data Integration to Knowledge-Driven Decision Support

Retrieval and SQL techniques can provide relevant answers when information is explicitly available in documents and databases. More complex questions, however, may require interpreting contractual concepts, obligations, rights, enforcement relations, and decision criteria that are not explicitly connected to the underlying data.

The semantic-aware extension introduces a formal semantic layer through **Semantic Onboarding**: heterogeneous contractual artifacts are transformed into ontology-enriched formal knowledge models that can be explored through logic-based reasoning.

<p align="center">
  <img src="assets/semantic-onboarding.png" alt="Semantic Onboarding methodology from representative data samples through formal model generation, TBox construction, ABox generation, ontology alignment, and human validation" width="100%">
</p>
<p align="center"><em>Semantic Onboarding methodology — ICSBT 2026, Figure 1.</em></p>

This progression is illustrated by competency questions such as:

- Which contractual obligations must a contractor fulfill?
- Which actions may the contracting party enforce?
- Which requests must be prioritized by the contractor?
- What penalties may apply in case of non-compliance?

In the 2026 study, a retrieval-based baseline matched expert cybersecurity criticality assessments in six of ten evaluated contracts, compared with ten of ten for the proposed semantic-aware approach. These results concern the specific case study rather than a general accuracy guarantee.

The broader methodological development is presented in [KOA](https://github.com/aseabramedeiros/koa) and in the [doctoral thesis repository](https://github.com/aseabramedeiros/thesis_repository).

## Repository Structure

| Directory | Purpose |
| --- | --- |
| [assets/](assets/) | Original research figures and translated visual examples. |
| [intelliagent-bi/](intelliagent-bi/) | BI-specific architecture, question-answer examples, visual analytics, evaluation, and semantic-aware extensions. |

The visual examples document outputs reported in the research papers. They are not interactive demonstrations or independently verified current contract records. Institutional data, operational details and software may be subject to disclosure restrictions.

## Research Papers

1. **Contrato360: uma aplicação de perguntas e respostas usando modelos de linguagem, documentos e bancos de dados.** SBBD 2024. [Proceedings (Portuguese)](https://sol.sbc.org.br/index.php/sbbd/article/download/30690/30493/)
2. **Contrato360 2.0: A Document and Database-Driven Question-Answer System using Large Language Models and Agents.** KDIR 2024. [DOI](https://doi.org/10.5220/0013070400003838) · [arXiv](https://arxiv.org/abs/2412.17942)
3. **Business Intelligence for Contract Management using Large Language Models and AI Agents.** ICSBT 2025. [DOI](https://doi.org/10.1007/978-3-032-08614-3_10)
4. **Improving Public Contract Management with LLMs: A Q&A System.** IMIS@ECAI 2025. [DOI](https://doi.org/10.1007/978-3-032-13869-9_1)
5. **Enhancing Business Intelligence for Contract Management: Semantic-Aware LLM-Based Analytics for Decision Support.** ICSBT 2026. [Conference program](https://www.insticc.org/node/technicalProgram/ICSBT/2026)

The research represents the authors' scientific and professional work and does not constitute an official institutional position of BNDES.
