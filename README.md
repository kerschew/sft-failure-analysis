# A Live Test of the Unlearned Sample Processing Pipeline
## 1. Purpose
The goal of this project is to test the SFT diagnostic pipeline from ["Why Supervised Fine-Tuning Fails to Learn: A Systematic Study of Incomplete Learning in Large Language Models"](https://aclanthology.org/2026.acl-long.1393.pdf) on a model used by the paper ([Llama 2](https://huggingface.co/meta-llama/Llama-2-7b)) and a new model unused by it ([google/gemma-4-E2B](https://huggingface.co/google/gemma-4-E2B)).
The pipeline is designed to lower the rate of unlearned fine-tuning training examples (i.e. examples the model fails after training is finished) by addressing five potential root causes:

1. **Incomplete Pre-Training:** Model isn't adequately pre-trained to understand the fine-tuning example
2. **PT/SFT Conflict:** Model *is* pretrained, but in a way that conflicts the SFT
3. **SFT/SFT Conflict:** Fine-tuning dataset has contradictory examples
4. **Left-Side Forgetting:** Information gained from early training examples is overwritten later in the training process
5. **Insufficient Training:** Fine-tuning ends before the example can be properly learned

Each of these root causes has an algorithm designed specifically to address them, which the authors use to test the prevalence of each root cause and how much each of their fixes help.
As SFT becomes increasingly relevant to AI development and increasingly demanding of data & compute, methods that make the process more data-efficient (like the ones in this paper) are highly relevant. By the authors' estimate, each fine-tuning dataset leaves about 15% of its examples unlearned, and even reducing this figure down to 10% would provide a lot of value to AI developers.

To see how well the pipeline generalizes, I will attempt to reproduce several results from the paper for both a:

* The frequencies of each root cause among unlearned examples (Table 10)
* The accuracy improvements of each algorithm, relative to a base fine-tuning process that doesn't use the pipeline at all (Tables 1 & 2, most of section 4)
* The prevalence of unlearned examples (average 15% of a given SFT dataset, section 3.1.4)

## 2. Methods
For this project, I will run two testing trials, one for our two models (gemma-4-e2b and llama-7B). Each trial goes as follows:

1. Obtain a fine-tuning dataset and convert it into multiple choice questions as described in the paper. This is used by the pipeline as an evaluation dataset. (Both trials will use the same dataset- a combination of SciQ, ARC-Easy and MedMCQA.)
2. Run *six* separate fine tuning jobs: one that uses none of the diagnostic tools, and five that use one of the diagnostic methods each. **Unlike in the paper**, LoRA will be used instead of a more traditional fine tuning method due to time constraints. 
3. Calculate accuracy scores for all six training jobs and compare them to obtain the accuracy improvements, unlearned example frequencies and root cause frequencies.
4. Build a couple charts describing the last three.

Once we have these metrics, we can compare each of the methods' performance on each model to gain a sense of both how well each method works and how well they generalize.

## 3. Evaluation
To evaluate the performance of each metric, we simply compare our baseline (no diagnostics) fine-tuned models to the models that were fine tuned using one of the methods.
Performance will be evaluated on the generated evaluation dataset (step 1 in methods) using accuracy.
The frequency of each diagnostic problem will be determined by comparing the baseline models to the non-baseline ones. If a training example remained unlearned by the base model but was successfully learned by a model that used a fix, we will assign the corresponding problem to that example.

## 4. Results
## 5. Discussion
## 6. Conclusion
gonna have to run this bad boy first ay?

6. 
