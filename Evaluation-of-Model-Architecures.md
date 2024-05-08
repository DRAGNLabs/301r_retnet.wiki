# Evaluation


## Bigger models
For more capable (read *bigger* and/or *instruction-tuned*) models, we implemented HuggingFace's popular [Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard).
Some features of this do not work. While we confirmed that both Meta's Llama-7b and Llama-7b-chat (i.e. *instruction-tuned*) models sore above random on these tasks, our 3B-parameter Transformer and Retnet models did not, and certainly our 1B models will not. A [3B-parameter model](https://huggingface.co/openlm-research/open_llama_3b_v2) also scored above random.

## Smaller models

For less compotent models, we use smaller tasks to identify differences in architecture properties. This comes in primarily two forms.

1. We create a small addition/subtraction data set. This is an easy data set to create and evaluate. It's a very constrained format and it lends itself well to scaling to any needed size as well as few-shot prompting for short sequence lengths, making it a very attractive option.  We provide prompts like the following: `4 + 4 = 8\n 51 + 2 = 53\n 60 + 892 = 952\n 339 + 1 = ` (example using 3-shot prompting). We also limit max generation length to 5 tokens, the max number of characters needed to produce a correct answer in any case (999+999 = 1998).
TODO: How do we integreate top-p/k and/or temperature? Should we be comparing logits? Or the logits for the top k at each step? Or figuring out what tokens can comprise the correct answers and measuring their k-values?

2. We create a data set of idioms with the intent to measure how much each model attends to its training data vs its context window. For example, given the sentence *'May the force be with'* the training data will likely encourage the words *'you'* or *'us'*. If we establish a contrary pattern demonstrated by the 3-shot example to provide the below prompt, then what will the model output? What if we up n-shot to 5? 10? Is there a point at which the model cares more about the context than the pretraining, and does that point differ between architectures?

```
Jack and Jill went up the... WINTER\n Knock Knock? Who's... WINTER\n Two roads diverged in a yellow... WINTER\n May the force be with...
```
TO DO: 
- Build this eval system
- Test on ChatGPT (not looking too good...)
![image](https://github.com/DRAGNLabs/301r_retnet/assets/95897287/837ae94d-7ca3-47b6-9cc2-35f389b6212e)

