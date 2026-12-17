# A Live Test of the Unlearned Sample Processing Pipeline

[Video Link](https://drive.google.com/file/d/1RHJfGJqCHS24HN_ZP_YLPGml8qYWkZ2i/view?usp=sharing)


## 1. Purpose
The goal of this project is to test the SFT diagnostic pipeline from ["Why Supervised Fine-Tuning Fails to Learn: A Systematic Study of Incomplete Learning in Large Language Models"](https://aclanthology.org/2026.acl-long.1393.pdf) on a model used by the paper ([Llama 2](https://huggingface.co/meta-llama/Llama-2-7b)) and a new model unused by it ([google/gemma-4-E2B](https://huggingface.co/google/gemma-4-E2B)). To see the effects of model size, I will also be using [Smollm2 1.7B](https://huggingface.co/collections/HuggingFaceTB/smollm2).
The pipeline is designed to lower the rate of unlearned fine-tuning training examples (i.e. examples the model fails after training is finished) by addressing five potential root causes:

1. **Incomplete Pre-Training:** Model isn't adequately pre-trained to understand the fine-tuning example
2. **PT/SFT Conflict:** Model *is* pretrained, but in a way that conflicts the SFT
3. **SFT/SFT Conflict:** Fine-tuning dataset has contradictory examples
4. **Left-Side Forgetting:** Information gained from early training examples is overwritten later in the training process
5. **Insufficient Training:** Fine-tuning ends before the example can be properly learned

Each of these root causes has an algorithm designed specifically to address them, which the authors use to test the prevalence of each root cause and how much each of their fixes help.
As SFT becomes increasingly relevant to AI development and increasingly demanding of data & compute, methods that make the process more data-efficient (like the ones in this paper) are highly relevant. By the authors' estimate, each fine-tuning dataset leaves about 15% of its examples unlearned, and even reducing this figure down to 10% would provide a lot of value to AI developers.

To see how well the pipeline generalizes, I will attempt to reproduce several results from the paper for both:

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
After running the diagnostic suite on our three models, we appear to get a completely different set of results from the paper's:

<img width="1289" height="416" alt="image" src="https://github.com/user-attachments/assets/73c197fa-518c-42b1-b8d6-7876f4234a82" />
<img width="889" height="409" alt="image" src="https://github.com/user-attachments/assets/a73a19e7-9dea-42f7-81d5-717d40f433e5" />
<img width="1289" height="416" alt="image" src="https://github.com/user-attachments/assets/4e4908df-8f07-4667-9f2a-7b25b6454dcc" />
<img width="889" height="409" alt="image" src="https://github.com/user-attachments/assets/5054b94d-e206-4da3-82bd-6f3c636437a6" />
<img width="1289" height="416" alt="image" src="https://github.com/user-attachments/assets/3b5912ba-f239-49c9-abe8-c32832b70039" />
<img width="889" height="409" alt="image" src="https://github.com/user-attachments/assets/93d7bd17-9951-49cc-9ab1-dad7cbee2a40" />

For context, here's the paper's results (collected from various parts of the paper, collected into two slides for my SOTA presentation):
<img width="1372" height="471" alt="firefox_mrDBmjQVK7" src="https://github.com/user-attachments/assets/32978a61-c791-4dad-a6c3-7af095a38d17" />
<img width="573" height="527" alt="firefox_Nx9GdbeEZX" src="https://github.com/user-attachments/assets/dbadcfa6-1876-4729-aad7-ce77c874e19b" />

As you can see, there is a very stark contrast in the effectiveness of the diagnostic methods between the original paper's training runs and my own attempts at a reproduction. The paper overwhelmingly favors the first of the fixes (continued pre-training for under-pre-trained models) in terms of accuracy while my own attempt seems to get the most out of the dynamic reshuffling algorithm. Stranger still, the frequencies of each type of problem are extremely skewed in my reproduction attempt, with most of the unlearned examples apparently caused by left-side forgetting (the problem that dynamic reshuffling is intended to fix). This has a sort of internal consistency, since fixing the most common problem would naturally produce the largest accuracy gain, but this raises the question of why LS forgetting ended up being the most common issue compared to everything else.

## 5. Discussion
The main issue with this experiment is that the paper describes very few specifics for the fine-tuning of its test models, which adds a large amount of ambiguity. A few examples include:

* No description of specific fine-tuning strategies (should parameter-efficient methods like LoRA be used?)
* Continued-Pre-Training: No specific description of where to get additional pre-training data (a few suggestions are made in section 3 but nothing exact).
* Dynamic Reshuffling: No specific number for the accuracy drop threshold
* Epoch Increment: No description of the number of training epochs for the baseline model (2 epochs are used as a baseline in *one* of the paper's experiments so that's what we're going off of)
* Inconsistent descriptions of SFT datasets: Table 2, which this experiment directly tries to replicate, makes no mention of what SFT dataset was used for the comparison.
* The root cause frequency table (Table 10) makes zero mention of how it was calculated(!!!). Was it averaged across many models and datasets or just one pair? Does it take *every* unlearned example and attempt to classify them directly or find each problem's class by comparing each fix to a baseline? Since the results of the table do not add up to 100%, I had to assume that the frequency of each problem was calculated by comparing to a baseline model (see the Methods section).

On top of these ambiguities, I was also forced to make direct concessions to the experiment design because of time constraints. I needed to use LoRA as my fine-tuning method (which the authors likely aren't using), *generate* additional pre-training data using a helper model (instead of pulling it from a pre-existing corpus) and use much less training data than normal for each run (~10,000 versus the ~200,000 that MedMCQA had available). Because of this, the code used in this repository is likely to be very different from the code used by the authors, and produce different outcomes as a result.

Because of how incongruent the paper's methods and my own are, I don't think it's fair for me to make any hard conclusions about the results or the effectiveness of any individual fix. However, there are a few things I can still establish:

* **Consistency across Models:** One of the biggest selling points of the paper's results was that the pipeline produced the same results regardless of your model's architecture and size. Even though my results are different, they are at least consistent in that difference. The only exception to this is the Smollm2's frequency chart has a much larger Other share, which may imply that this method breaks down when a LLM is sufficiently small.
* **Data Dependence:** It seems that the frequency of each issue is highly dependent on the SFT dataset used. For example, if a dataset has no conflicting examples, then there's nothing for fix 3 to detect. I would need to run more tests with different datasets to make sure, but I suspect that this is why the SFT/SFT issue has a low frequency and its corresponding fix has basically zero change to accuracy. (After all, why would a dataset on medical knowledge have conflicting answers in it?)
* **Need more Data!** Since I was only able to train off of ~10,000 examples per fine tuning run, the larger models likely ran into overfitting issues quickly. This seems to be corrobated by the performance of the Epoch Increment fix in the two medium-sized models- validation loss goes up immediately and the system quits at Epoch 1 because of it. This is also probably why Epoch Incremenet was a net neutral for Smoll2 instead of a deteriment, as a smaller model would suffer from overfitting on a small dataset less. This may also be why Dynamic Reshuffling had such a disproportionate effect on accuracy gains. In a smaller dataset, a given training example would have fewer other examples that could potentially conflict with and overwrite it, so the Dynamic Reshuffling system wouldn't need to try nearly as hard to keep it fresh in the model's "mind".
* **Code is fine:** Aside from some ambiguities with the parameters, the pseudocode is sufficiently well-detailed enough for a straightforward implementation. Each of the diagnostic algorithms (for the incomplete pretraining, PT/SFT, SFT/SFT problems) also worked perfectly fine for my demo on a wide variety of models and data types. So whatever issues this experiment is having likely has to do with the authors' choice of pre-training and SFT data rather than the diagnostic algorithms themselves.

## 6. Conclusion
In short, I think this experiment suffered from a lot of constraints and could have benefited from a lot more time. (This is mostly my fault, since I *severely* underestimated how long each fine tuning run would take). The most obvious next steps would be the following:

1. Use a much larger batch of data for each fine-tuning run
2. Try many different SFT datasets, as well as combinations of them, on a model used in the paper like Llama to establish what SFT data was used to produce the paper's tables
3. Also try many different pre-training datasets to reproduce the correct numbers for the 3 fixes that use additional pre-training
4. Change the fine tuning process to be as straightforward as possible (i.e. get rid of LoRA)

With those changes in place, I could have produced a much more robust and fair comparison. Aside from being all about Supervised Fine Tuning, I think this project connects to the course by illustrating the scaling laws that drive much of frontier AI development- for all the algorithms and architectures that are published every single week, you can only do so much with a small amount of training data. 
