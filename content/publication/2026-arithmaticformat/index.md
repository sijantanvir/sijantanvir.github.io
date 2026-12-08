---
title: "Are Arithmetic Heuristic Neurons Form-Invariant? A Mechanistic Analysis of Symbols, Text, and Code in LLMs"

# Publication name and optional abbreviated publication name.
publication: ""
publication_short: "*In Proceedings of the 9th BlackboxNLP Workshop: Analyzing and Interpreting Neural Networks for NLP, co-located with EMNLP 2026*" # This appears in citation styled cards
venue: "BlackboxNLP @ EMNLP 2026"

authors:
- Sharath Naganna
- Tanvir Ahmed Sijan
- Uddipta Kalita

equal_contributors:
- 0
- 1

publication_types:
- "1"

featured: false
serial: 3 # Homepage order; higher values appear first.

date: "2026-10-25T00:08:00"

doi: ""
doi_text: ""

url_preprint: ""
url_preprint_text: ""
external_link: "https://github.com/SharathHN/format-invariant-arithmetic"
external_link_text: "Code"
url_pdf: "https://aclanthology.org/2026.blackboxnlp-1.34/"
url_pdf_text: "PDF"
url_video: ""
video_preview: false
video_text: ""
video_disabled: false
video_disabled_text: ""

summary: 'Large language models often succeed on one formulation of a problem while failing on an equivalent formulation. Whether these failures arise from distinct internal circuits or different activation states of a shared circuit remains unknown. Recent mechanistic interpretability studies suggest that arithmetic in LLMs emerges from a "bag of heuristics," encoded by a sparse set of MLP neurons that represent distinct arithmetic strategies. We investigate whether arithmetic heuristic neurons are form-invariant across symbolic arithmetic, natural language word problems, and Python code in three Llama-3 models. In each format, we identify arithmetic heuristic neurons using a two-stage pipeline combining attribution patching and activation patching. A compact set of neurons is shared across all three formats, and targeted interventions show this shared circuit is both necessary and sufficient for late-layer arithmetic computation. Transferring the shared neurons'' activations from a successful execution in one format to a failed execution in another recovers most incorrect predictions, exceeding 97% for addition and subtraction, indicating that cross-format failures arise from activation states rather than distinct circuits. Moreover, shared neurons consistently belong to the same heuristic families across formats, demonstrating that arithmetic computation in LLMs is largely form-invariant at the neuron level'
---
