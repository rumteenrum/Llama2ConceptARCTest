# Benchmarking Llama 2 on ConceptARC

We evaluated **Llama 2 13B Chat** on **480 ConceptARC test inputs** to see whether it could infer a grid transformation from a few examples and apply it to a new grid. The Python evaluation covers 16 concept groups, including counting, ordering, and spatial relationships. [ConceptARC benchmark](https://arxiv.org/abs/2305.07141)

The model matched the expected output sequence on **12 of 480 inputs (2.5%)** within three attempts.

[Study report (PDF)](Group_8_Comparing_Humans_And_Llama_2_On_Abstraction_and_Reasoning_Tasks.pdf) · [Evaluation notebook](Final_Llama2_ARC_test.ipynb)

## How we evaluated the model

- **Prompt design.** Presented the grids as text, with a worked example, task-specific demonstration pairs, and a test input for the model to transform.
- **Inference.** Ran a pinned Llama 2 13B Chat version through Replicate at a temperature of 0.5. The notebook checked the prompt length and allowed up to two retries with feedback after an incorrect answer.
- **Scoring and analysis.** Compared predictions with reference outputs, recorded attempt counts, and exported per-input results to Excel for analysis across concept groups.

## What we found

| Measure | Count | Rate |
| --- | ---: | ---: |
| Exact digit sequence on the first attempt | 9 / 480 | 1.9% |
| Exact digit sequence within three attempts | 12 / 480 | 2.5% |
| Matching digit count in the saved response | 82 / 480 | 17.1% |

Retries recovered three additional correct sequences. Center was the strongest concept group (4 of 30 exact matches), followed by Order (3 of 30). For context, prior studies reported 91% for humans using a visual interface and 33% for GPT-4 using one-shot text prompts. [Saved Llama 2 results](Final_Llama2_ARC_test.ipynb) · [Human benchmark](https://arxiv.org/html/2305.07141) · [GPT-4 study](https://arxiv.org/html/2311.09247)

The notebook scores digit sequences after stripping formatting, including row boundaries. The report’s “dimension accuracy” measures matching digit counts, which can occur even when the predicted and expected grids have different shapes.

## Explore or rerun

The notebook includes the original outputs. To run it again, extract the [prompt archive](New_Prompts.rar) and [answer archive](New_Correct_Answers.rar) into `New_Prompts/` and `New_Correct_Answers/` beside the notebook, with matching filenames directly inside the two folders.

Use a Jupyter environment with `replicate`, `pandas`, `tqdm`, `transformers`, `sentencepiece`, and `openpyxl`. Set `REPLICATE_API_TOKEN` in the environment before launching Jupyter. The notebook uses the pinned Replicate model and a Hugging Face tokenizer, and the export cell writes `results_full.xlsx`.

## Authors

Parisa Foroozande Nejad, Ramtin Reyhani Kivi, and Ehsan Eslami Shafigh. [January 2024 study report](Group_8_Comparing_Humans_And_Llama_2_On_Abstraction_and_Reasoning_Tasks.pdf)
