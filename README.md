# Ontology-Guided Multimodal Agent for Automated Knowledge Graph Population

### A Case Study of WiSHGraph

This project explores how a pretrained multimodal large language model (LLM) can extract knowledge from social media posts (text and images) and populate an RDF knowledge graph guided by a formal ontology. WiSHGraph, an ontology for digital rituals, serves as the case study. The approach relies on prompting and in-context learning rather than model training or fine-tuning.

## Workflow

- **Knowledge preparation:** Interpret the ontology and optional annotated reference examples, generate extraction guidelines, and save human-approved knowledge profiles for reuse.
- **Knowledge extraction:** Analyze unseen multimodal data, generate RDF instances (ABox), perform deterministic validation and bounded LLM correction, and obtain human approval before updating the target knowledge graph.

## Technologies

- **LangGraph:** `StateGraph`, shared state, nodes, conditional edges, feedback loops, in-memory checkpointing, and human-in-the-loop review using `interrupt` and `Command`.
- **LangChain & Google Gemini:** Multimodal LLM integration, prompt-based ontology interpretation and knowledge extraction.
- **RDFLib:** Ontology parsing, RDF validation and incremental knowledge graph population in Turtle format.
- **Jupyter Notebook & ipywidgets:** Interactive workflow execution and human review, with sequential batch processing of up to 10 cases.

## Getting Started

Open [Ontology_Agent.ipynb](Ontology_Agent.ipynb), run the cells in order, and provide a Gemini API key when prompted. Use the interactive interface to select an ontology or existing knowledge profile, input cases, and a target knowledge graph.

Only formally valid, human-approved instances are added to the target graph. The original ontology remains unchanged.
