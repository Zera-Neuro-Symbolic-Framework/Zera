# Zera

**Zera** is a research prototype for auditable Generative AI hazard likelihood assessment. It combines ontology-guided Large Language Model (LLM) extraction with symbolic reasoning over an AI hazard ontology to produce traceable likelihood assessments for selected GenAI hazards.

The repository also includes an **LLM-only baseline notebook**. This makes it possible to compare a neuro-symbolic assessment workflow against a direct prompting workflow where the LLM produces the hazard likelihood assessment end to end.

> Zera is intended as a research and decision-support prototype. It is not a standalone compliance certification tool and should not replace expert review.

## Repository structure

```text
.
├── Zera.ipynb
├── LLMOnly.ipynb
├── ZeHazards.rdf
├── UseCases/
│   ├── UseCase_RailwayOperator.json
│   ├── UseCase_ContractGenerator.json
│   └── UseCase_MedicalDecision2.json
├── Assessments/
│   ├── ContractGenerator_Assessment.xlsx
│   ├── RailwayOperator_Assessment.xlsx
│   └── MedicalDecisionSupport_Assessment.xlsx
├── LICENSE
├── LICENSE-RESOURCES
└── README.md
```

## Main files

| Path | Description |
| --- | --- |
| `Zera.ipynb` | Neuro-symbolic Zera pipeline. It performs ontology-guided extraction from use-case material, populates a case-specific knowledge graph, applies symbolic reasoning, aggregates EO/ED ratings, and derives final hazard likelihoods. |
| `LLMOnly.ipynb` | LLM-only baseline. It prompts an LLM to directly assess EO, ED, and final likelihood for each hazard from the use-case description and hazard definitions. |
| `ZeHazards.rdf` | Ontology used by the Zera pipeline to represent AI hazards, system properties, criteria, and likelihood reasoning concepts. |
| `UseCases/` | JSON use-case descriptions used as notebook inputs. |
| `Assessments/` | Spreadsheet assessment files for the corresponding use cases. These can be used as reference material when comparing outputs. |
| `LICENSE` | MIT License for source code, including the notebooks and supporting scripts. |
| `LICENSE-RESOURCES` | Creative Commons Attribution 4.0 International license notice for research resources such as the ontology, use-case files, and assessment spreadsheets, unless otherwise noted. |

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

- Hallucination
- Prompt injection
- Non-malicious misuse
- Unmet objective
- Unwanted or unlawful use of personal data in input
- Unwanted or unlawful output of personal data
- User overreliance on AI / automation bias
- Lack of transparency in AI systems with a user interface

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
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Make sure the ontology file is available at the repository root:

```text
ZeHazards.rdf
```

Set your API key locally. For Together, for example:

```python
import os
os.environ["TOGETHER_API_KEY"] = "<your-api-key>"
```

Do **not** commit API keys to GitHub. Use environment variables, notebook secrets, or another local secret-management mechanism.

## Running the Zera neuro-symbolic pipeline

Open `Zera.ipynb` and run the cells in order.

Before running the full pipeline, check that the ontology file name matches the repository:

```python
ontology_name = "ZeHazards.rdf"
```

Then choose a use case from the `UseCases/` folder, for example:

```python
use_case_name = "UseCase_RailwayOperator"
use_case = "UseCases/" + use_case_name + ".json"
```

If your notebook constructs the input path automatically as `use_case_name + ".json"`, either update that cell to include the `UseCases/` folder or move/copy the selected use-case JSON file to the notebook root while running the experiment.

The Zera notebook produces assessment outputs such as:

- a CSV summary of hazard likelihood assessments
- a hazard-level reasoning log
- a graph / traceability log for inspecting extracted ontology instances

## Running the LLM-only baseline

Open `LLMOnly.ipynb` and select the same use case, for example:

```python
use_case_name = "UseCase_RailwayOperator"
use_case_input = "UseCases/" + use_case_name + ".json"
```

Then configure the model and API key in the notebook, for example:

```python
MODEL_NAME = "meta-llama/Llama-3.3-70B-Instruct-Turbo"
```

The LLM-only notebook produces direct LLM hazard assessments and, where implemented, validates whether the final likelihood label is consistent with the EO/ED likelihood matrix.

## Use cases and reference assessments

The repository currently includes three use-case JSON files:

| Use-case JSON | Reference assessment |
| --- | --- |
| `UseCases/UseCase_RailwayOperator.json` | `Assessments/RailwayOperator_Assessment.xlsx` |
| `UseCases/UseCase_ContractGenerator.json` | `Assessments/ContractGenerator_Assessment.xlsx` |
| `UseCases/UseCase_MedicalDecision2.json` | `Assessments/MedicalDecisionSupport_Assessment.xlsx` |

The assessment spreadsheets can be used to inspect or compare reference hazard assessments against notebook outputs.

## Output files

Depending on the selected notebook and use case, generated files may include names such as:

```text
<UseCaseName>_Assessment.csv
<UseCaseName>_HazardLog.txt
<UseCaseName>_FullGraph.txt
<UseCaseName>_ExecutionLog.txt
```

Generated outputs are experiment artifacts. If they are large or frequently regenerated, consider adding an `Outputs/` folder and excluding generated logs from version control.

## Notes for contributors

- Keep `ZeHazards.rdf` synchronized with the rule and path assumptions in `Zera.ipynb`.
- Keep use-case JSON files in `UseCases/` and reference spreadsheets in `Assessments/`.
- When adding a new use case, add both the JSON input and, if available, the corresponding assessment spreadsheet.
- Avoid committing secrets, API keys, local cache files, or generated notebook checkpoints.

## Citation

If you use or build on this prototype, please cite the accompanying Zera paper once citation details are available.

```bibtex
@inproceedings{zera,
  title     = {Zera: Bridging LLMs and Ontologies for Auditable AI Hazard Assessment},
  author    = {Gan, Lisa-Yao and Obretincheva, Nicole and Schnitzer, Ronald and Himmelhuber, Anna and Zillner, Sonja and Diepold, Klaus and Simperl, Elena},
  year      = {2026},
  note      = {Preprint / proceedings details forthcoming}
}
```

## License

This repository uses a dual-license structure:

- **Code and notebooks** are licensed under the MIT License. See [`LICENSE`](LICENSE).
- **Research resources** are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See [`LICENSE-RESOURCES`](LICENSE-RESOURCES). This applies to `ZeHazards.rdf`, `UseCases/`, and `Assessments/`, unless a file states otherwise.

When reusing the research resources, please provide appropriate attribution to the Zera project and cite the accompanying paper once citation details are available.
