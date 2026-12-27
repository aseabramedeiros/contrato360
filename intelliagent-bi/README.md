# IntelliAgent BI

**Agent-Based Business Intelligence for Contract Management**

[Back to Contrato360](../README.md)

IntelliAgent BI extends the Contrato360 question-answering application toward analytical decision support. It orchestrates agents responsible for retrieving data from contract documents and databases, contextualizing answers, generating insights, and producing visualizations.

## Architecture

<p align="center">
  <img src="../assets/intelliagent-architecture.png" alt="IntelliAgent orchestrating RAG, SQL, prompt generation, LLM answer generation, insight and visualization agents" width="100%">
</p>
<p align="center"><em>IntelliAgent BI system architecture — ICSBT 2025, Figure 2.</em></p>

- **RAG Agent:** retrieves relevant information from contractual documents.
- **SQL Agent:** queries structured contract data.
- **Prompt generation and LLM:** integrate retrieved evidence into contextualized answers.
- **Insight Agent:** examines answers and data to support analytical interpretation.
- **Visualization Agent:** generates graphical representations where appropriate.

## Representative BI Questions

The examples below are outputs reported in the ICSBT 2025 paper, not new executions of the application.

### Cross-contract comparison

**Question:** How do we compare the five most valuable contracts in 2024 and 2023?

<p align="center">
  <img src="../assets/contract-value-comparison.png" alt="Comparison of five highest-value contracts in 2024 and 2023" width="100%">
</p>
<p align="center"><em>Visualization generated for the contract comparison — Figure 5.</em></p>

### Budget forecasting

**Question:** Considering that all active contracts will be renegotiated at expiry with an increase of 5%, forecast the total budget per year for the next five years.

<p align="center">
  <img src="../assets/budget-forecast-answer.png" alt="Forecast response with values for 2024 to 2027 and a caveat that no contracts ending in 2028 were found in the sample" width="750">
</p>
<p align="center">
  <img src="../assets/budget-forecast-chart.png" alt="Line chart of the conditional budget forecast from 2024 through 2027" width="750">
</p>
<p align="center"><em>Forecast answer and visualization — Figures 6 and 7. The example is conditional on the stated 5% increase and includes only the four years for which the sample supplied values.</em></p>

### Risk and service-level agreements

**Question:** Analyze the risks associated with contracts related to supporting databases.

<p align="center">
  <img src="../assets/risk-assessment-example.png" alt="Example response comparing penalties and service-level terms for Oracle and SQL Server support contracts" width="850">
</p>
<p align="center"><em>Risk-assessment response reported by the system — Figure 3.</em></p>

**Question:** Compare the SLAs related to the contracts for supporting databases.

<p align="center">
  <img src="../assets/sla-comparison.png" alt="Example comparative response about service-level agreements in two database support contracts" width="850">
</p>
<p align="center"><em>SLA comparison response — Figure 8.</em></p>

These responses illustrate the ability to synthesize cross-contract information; they do not establish the correctness or completeness of each assessment. The evaluation revealed substantial limitations in risk and compliance questions.

## Evaluation

The ICSBT 2025 study involved contract management and support staff and used a corpus of 75 IT contracts. The assessment considered accuracy, relevance, and explainability. Selected question-level results reported in Table 1 are:

| Competency question | Reported accuracy |
| --- | ---: |
| Total IT expenses for 2024 | 90% |
| Top-performing vendors | 90% |
| Impact of extending expiring contracts | 85% |
| Contracts up for renewal | 80% |
| Projected expenses for next year | 70% |
| High-risk contracts | 30% |
| Regulatory compliance | 30% |
| SLA differences | 30% |

These are results for individual competency questions in the reported evaluation, not an overall system accuracy or a generalization to other domains. The gap between descriptive analytics and tasks that depend on complex domain semantics motivated the introduction of a formal semantic layer.

## Semantic-Aware BI

The subsequent ICSBT 2026 research introduces a semantic-aware architecture that integrates IntelliAgent with ontology-aligned executable knowledge models and decision rules. Specialized analytical agents complement knowledge-grounded exploration.

<p align="center">
  <img src="../assets/semantic-aware-architecture.png" alt="IntelliAgent connected to specialized analytical agents, a semantic layer grounded in the service contract ontology and decision rules, and contract onboarding into Prolog models" width="100%">
</p>
<p align="center"><em>Semantic-aware decision-support architecture — ICSBT 2026, Figure 2.</em></p>

The proposed architecture moves from information integration and probabilistic synthesis toward explicit representation of contract semantics. See [KOA](https://github.com/aseabramedeiros/koa) for the broader research on knowledge construction and exploration for decision support.

## Research Papers

- *Business Intelligence for Contract Management using Large Language Models and AI Agents.* ICSBT 2025. [DOI](https://doi.org/10.1007/978-3-032-08614-3_10)
- *Enhancing Business Intelligence for Contract Management: Semantic-Aware LLM-Based Analytics for Decision Support.* ICSBT 2026. [Conference program](https://www.insticc.org/node/technicalProgram/ICSBT/2026)
