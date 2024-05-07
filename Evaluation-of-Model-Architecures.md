# Evaluation


## Bigger models
For more capable (read *bigger* and/or *instruction-tuned*) models, we implemented HuggingFace's popular [Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard).
Some features of this do not work. While we confirmed that both Meta's Llama-7b and Llama-7b-chat (i.e. *instruction-tuned*) models sore above random on these tasks, our 3B-parameter Transformer and Retnet models did not, and certainly our 1B models will not. A [3B-parameter model](https://huggingface.co/openlm-research/open_llama_3b_v2) also scored above random.

## Smaller models

For less compotent models, we use smaller tasks to identify differences in architecture properties. This comes in primarily two forms.

1. We create a small addition/subtraction data set. This is an easy data set to create and evaluate. It's a very constrained format and it lends itself well to scaling to any needed size as well as few shot prompting for short sequence lengths, making it a very attractive option. We provide prompts like the following: `4 + 4 = 8\n 51 + 2 = 53\n 60 + 892 = 952\n 339 + 1 = ` (example using 3-shot prompting).
