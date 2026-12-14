# Zera

**Zera** is a research prototype for auditable Generative AI hazard likelihood assessment. It combines ontology-guided Large Language Model (LLM) extraction with symbolic reasoning over the **Zera ontology** to produce traceable likelihood assessments for selected GenAI hazards. This work accompanies the paper "Zera: Bridging Large Language Models and Ontologies for Auditable AI Hazard Assessment", currently under review at the Journal of Web Semantics (Special Issue on Ethics in Knowledge Engineering).

The repository also includes an **LLM-only baseline notebook**. This makes it possible to compare a neuro-symbolic assessment workflow against a direct prompting workflow where the LLM produces the hazard likelihood assessment end to end.

> Zera is intended as a research and decision-support prototype. It is not a standalone compliance certification tool and should not replace expert review.


## Main files and folders

| Path | Description |
| --- | --- |
| `Zera.ipynb` | Neuro-symbolic Zera pipeline. It performs ontology-guided extraction from questionnaire material, populates a case-specific knowledge graph, applies symbolic reasoning, aggregates EO/ED ratings, and derives final hazard likelihoods. |
| `LLMOnly.ipynb` | LLM-only baseline. It prompts an LLM to directly assess EO, ED, and final likelihood for each hazard from the questionnaire material and hazard definitions. |
| `ZeraOntology.rdf` | Ontology used by the Zera pipeline to represent AI hazards, system properties, criteria, and likelihood reasoning concepts. |
| `Questionnaires/` | Synthetic JSON questionnaire inputs used by the notebooks. |
| `ExpertBaseline/` | Synthetic spreadsheet assessment files used as expert baseline/reference material for comparison. |
| `Results/Zera/` | Precomputed outputs from the neuro-symbolic Zera workflow, grouped by use case and model. |
| `Results/LLMOnly/` | Precomputed outputs from the direct LLM-only baseline, grouped by use case and model. |
| `LICENSE` | MIT License for source code, including the notebooks and supporting scripts. |
| `LICENCE-RESOURCES` | Creative Commons Attribution 4.0 International license notice for research resources such as the ontology, questionnaire files, expert baseline spreadsheets, and result artifacts, unless otherwise noted. |

## What Zera does

Zera separates evidence extraction from risk assessment logic:

1. **Ontology-guided extraction**  
   Questionnaire-style use-case descriptions are processed by an LLM and mapped to ontology-conformant structures.

2. **Knowledge graph construction**  
   Extracted values are inserted into a case-specific ontology/knowledge graph.

3. **Symbolic reasoning**  
   Ontology axioms and SWRL rules infer criterion-level evidence for each hazard.

4. **EO/ED aggregation**  
   Criterion-level results are aggregated into:
   - **EO**: Exposure / Occurrence
   - **ED**: Exploitability / Detection

5. **Final likelihood assessment**  
   A final likelihood label is derived from the EO/ED likelihood matrix.

This design makes missing or underspecified evidence more visible than an unconstrained end-to-end LLM judgement, because the symbolic layer can expose criteria for which no supporting evidence was found.

## What the LLM-only baseline does

`LLMOnly.ipynb` provides a direct-prompting baseline. Instead of using the ontology and symbolic reasoning layer, the notebook asks an LLM to produce the assessment directly.

For each hazard, the baseline typically returns:

- EO rating
- ED rating
- final likelihood label
- reasoning text
- matrix-compliance status, where applicable

This baseline is useful for comparing the direct LLM approach against the more structured Zera pipeline.

## Assessed hazards

The current prototype focuses on the following GenAI hazards:

- Hallucination: The generation of content that appears plausible but is factually incorrect. 
- Prompt injection: Crafting instructions to hijack a model into following unintended requests.
- Non-malicious misuse: Using the AI for tasks outside its verified capabilities (e.g., complex logic).
- Unmet objective: Outputs that are correct but irrelevant or incomplete with respect to user intent.
- Unwanted or unlawful use of personal data in input: Unauthorized presence of personal data in training or RAG sources.
- Unwanted or unlawful output of personal data: Inadvertent inclusion of sensitive data in model responses.
- User overreliance on AI / automation bias: Implicit trust in AI-generated content leading to a failure in critical judgment.
- Lack of transparency in AI systems with a user interface: Failure to inform users that they are interacting with an AI system.

## Requirements

The notebooks are Python-based and use common notebook tooling such as Jupyter or Google Colab.

Main Python dependencies include:

```bash
pip install owlready2 together pandas rdflib openai openpyxl
```

Depending on the notebook cells you run, you may also need:

- Python 3.10+
- Java, for HermiT reasoning through `owlready2`
- an API key for the selected LLM provider

The notebooks currently use Together-hosted models / OpenAI-compatible chat-completion calls. You can adapt them to another provider by changing the client initialization and model call.

## Setup

Clone the repository:

```bash
git clone https://github.com/Zera-Neuro-Symbolic-Framework/Zera.git
cd Zera
```

Make sure the ontology file is available at the repository root:

```text
ZeraOntology.rdf
```

Set your API key locally. For Together, for example:

```python
import os
os.environ["TOGETHER_API_KEY"] = "<your-api-key>"
```

## Running the Zera neuro-symbolic pipeline

Open `Zera.ipynb` and run the cells in order.

Before running the full pipeline, check that the ontology file name matches the repository:

```python
ontology_name = "ZeraOntology.rdf"
```

Then choose a questionnaire from the `Questionnaires/` folder, for example:

```python
use_case_name = "UseCase_ContractGenerator"
use_case = "Questionnaires/" + use_case_name + ".json"
```

The Zera notebook produces outputs such as:

- a CSV summary of hazard likelihood assessments
- a hazard-level reasoning log
- a full graph / traceability log for inspecting extracted ontology instances

For the checked-in result artifacts, these files are stored under:

```text
Results/Zera/<UseCaseName>/<ModelName>/
```

## Running the LLM-only baseline

Open `LLMOnly.ipynb` and select the same questionnaire, for example:

```python
use_case_name = "UseCase_ContractGenerator"
use_case_input = "Questionnaires/" + use_case_name + ".json"
```

Then configure the model and API key in the notebook, for example:

```python
MODEL_NAME = "gpt-5"
```

The LLM-only notebook produces direct LLM hazard assessments and, where implemented, validates whether the final likelihood label is consistent with the EO/ED likelihood matrix.

For the checked-in result artifacts, these files are stored under:

```text
Results/LLMOnly/<UseCaseName>/<ModelName>/
```

## Questionnaires and expert baseline assessments

The questionnaire descriptions and expert baseline spreadsheets in this repository are synthetic research resources. 

The repository currently includes two synthetic questionnaire JSON files:

| Questionnaire JSON | Expert baseline assessment |
| --- | --- |
| `Questionnaires/UseCase_ContractGenerator.json` | `ExpertBaseline/ContractGenerator_Assessment.xlsx` |
| `Questionnaires/UseCase_MedicalDecision2.json` | `ExpertBaseline/MedicalDecisionSupport_Assessment.xlsx` |

The expert baseline spreadsheets can be used to inspect or compare reference hazard assessments against notebook outputs.

## Result files

The repository includes precomputed result artifacts for both the Zera pipeline and the LLM-only baseline.

For the Zera pipeline, generated files follow this pattern:

```text
Results/Zera/<UseCaseName>/<ModelName>/<UseCaseName>_Assessment.csv
Results/Zera/<UseCaseName>/<ModelName>/<UseCaseName>_HazardLog.txt
Results/Zera/<UseCaseName>/<ModelName>/<UseCaseName>_FullGraph.txt
```

For the LLM-only baseline, generated files follow this pattern:

```text
Results/LLMOnly/<UseCaseName>/<ModelName>/<UseCaseName>_<ModelName>_Assessment.csv
Results/LLMOnly/<UseCaseName>/<ModelName>/<UseCaseName>_<ModelName>_ExecutionLog.txt
```

## License

This repository uses a dual-license structure:

- **Code and notebooks** are licensed under the MIT License. See [`LICENSE`](LICENSE).
- **Research resources** are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See [`LICENCE-RESOURCES`](LICENCE-RESOURCES). This applies to `ZeraOntology.rdf`, `Questionnaires/`, `ExpertBaseline/`, and `Results/`, unless a file states otherwise.

When reusing the research resources, please provide appropriate attribution to the Zera project and cite the accompanying paper once citation details are available.
