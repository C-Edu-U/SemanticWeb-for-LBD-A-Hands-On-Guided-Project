# Semantic Web for Linked Building Data: A Hands-On Guided Project

A fully worked Jupyter notebook that teaches the fundamentals of the Semantic Web (RDF, ontologies, reasoning, SHACL and SPARQL) by applying them, step by step, to a real building model.

You start from an IFC file of a two-storey house and finish with a knowledge graph that:

- describes the building with standard ontologies (BOT, SOSA, PROV-O, OWL-Time),
- links the design to (simulated) observations from site cameras,
- validates itself with SHACL,
- answers questions with the evidence and provenance behind every answer,
- runs in a real triplestore (Oxigraph),
- and can be queried in plain English through a language model running on your own computer.

Everything builds toward one question a construction manager might ask:

> *"Which walls on Level 2 were confirmed by the site camera after November 15?"*

## Why I made this

I built this project to cement what I was learning about the Semantic Web and Linked Building Data. Working through one real building, from the raw file to a question answered with evidence, is what made the ideas click for me, and I'm sharing it so others can learn the same way.

If you come from data engineering or data science, much of this will feel familiar: ingest, transform, validate, store, query. What changes is the data model, and the notebook compares each new idea with what you already know from tables and SQL.

## Who it is for

- **AEC professionals** (architects, engineers, BIM coordinators) who want to understand Linked Building Data in practice.
- **Data engineers, data scientists and developers** who want to learn knowledge graphs on a realistic dataset.

You need basic Python. Familiarity with pandas and SQL helps. No prior knowledge of RDF, ontologies or IFC is assumed. Plan about 2 to 3 hours for a first pass.

## What you will learn

| # | Section | Topics |
|---|---|---|
| 1–2 | The dataset, exploring IFC | IFC, entities, GlobalIds, property sets, spatial structure |
| 3 | RDF from scratch | Triples, IRIs, literals, prefixes, blank nodes |
| 4 | Ontologies | BOT, classes and properties, TBox and ABox |
| 5–6 | IFC to RDF, serialization | Mapping rules, Turtle, JSON-LD |
| 7 | Reasoning | RDFS inference |
| 8 | SPARQL | Triple patterns, aggregation, property paths |
| 9 | SHACL | Validation, open vs closed world |
| 10–12 | Site observations and matching | SOSA, PROV-O, OWL-Time, named graphs, provenance |
| 13 | Triplestore | Oxigraph |
| 14 | GraphRAG | Text-to-SPARQL with a local LLM, grounding |
| 15 | Recap | Next steps, further reading |

Each section refers to numbered entries in the companion glossary, [SemanticWeb_LBD_Glossary.pdf](SemanticWeb_LBD_Glossary.pdf). Exercises come with hidden solutions.

## Requirements

The notebook is designed to **run locally in Jupyter**. Section 14 talks to a language model served by [Ollama](https://ollama.com) on `localhost`, which cloud notebook services cannot reach.

| Requirement | Details |
|---|---|
| Python | 3.10 or newer (tested with 3.12) |
| Jupyter | JupyterLab (installed by `requirements.txt`), classic Notebook, or VS Code with the Jupyter extension |
| Python libraries | `ifcopenshell`, `rdflib`, `pyshacl`, `owlrl`, `pyoxigraph`, `pandas` (see `requirements.txt`) |
| Internet access | First run only: to install the libraries and download the building model (about 2.4 MB) |
| Ollama *(section 14 only)* | Ollama installed and running, with the `qwen2.5:3b` model (about 2 GB on disk) |
| Hardware | Any recent laptop; at least 8 GB of RAM for the language model. No GPU required |

Sections 0 to 13 do not need Ollama. Without it, section 14 runs in an offline demo mode, so the notebook always runs from top to bottom.

## Getting started

```bash
git clone https://github.com/C-Edu-U/Semantic-Web-for-LBD-A-Hands-On-Guided-Project.git
cd Semantic-Web-for-LBD-A-Hands-On-Guided-Project

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab SemanticWeb_and_LBD_Guided_Project.ipynb
```

Then run the notebook from the top (**Kernel → Restart Kernel and Run All Cells**), or one cell at a time while you read.

### Optional: the local language model (section 14)

1. Install Ollama from [ollama.com/download](https://ollama.com/download).
2. Download the model: `ollama pull qwen2.5:3b`
3. Make sure Ollama is running (`ollama serve` if it is not already running in the background), then re-run section 14.

To use a different model or Ollama address, set the `OLLAMA_MODEL` or `OLLAMA_URL` environment variables before starting Jupyter.

## Files

| File | Purpose |
|---|---|
| `SemanticWeb_and_LBD_Guided_Project.ipynb` | The guided project |
| `SemanticWeb_LBD_Glossary.pdf` | Numbered definitions, examples and links for the terms the notebook refers to |
| `requirements.txt` | Python libraries needed to run it |
| `data/` | Created on first run: the downloaded IFC model |
| `output/` | Created on first run: the Turtle and TriG files the notebook produces |

## Data and attribution

The building model is the **Duplex Apartment** from the buildingSMART community sample files, used under the Creative Commons Attribution 4.0 license:
BSI (2020) "Duplex Apartment Test Files," buildingSMART International, https://github.com/buildingsmart-community/Community-Sample-Test-Files

All camera observations in the notebook are **simulated** for teaching purposes and are labelled as such inside the data.

## License

- **Code** (the code in the notebook, including the exercise solutions, and `requirements.txt`): [MIT License](LICENSE).
- **Written material** (the explanations in the notebook, this README and the glossary): [Creative Commons Attribution 4.0 International](LICENSE-CC-BY-4.0.txt). You may share and adapt it, as long as you credit the author.

The building model is not covered by these licenses; it keeps its own, described above.

## Author

Carlos Eduardo Ugarteche Virhuez
