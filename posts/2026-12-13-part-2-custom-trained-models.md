# Reliable and Intelligent: Why Custom Machine Learning Models Are Worth Building Now

*2026-12-13 — AI, machine-learning, engineering, implementation, automation*

In 2026, when we think of AI, we think of LLMs. But the older kind of machine learning, the custom-trained model, still has a place in your technology stack, and LLMs are the reason it's easier than ever to build one. That probably sounds funny to hear, but it speaks to how quickly this space is moving.

In my experience, the number one problem for anyone implementing LLMs is that the model hallucinates answers. The second is answers that are factually correct but focus on the wrong part of the question. In short, they are unreliable. This is where a custom-trained model shines. It still gets some answers wrong, but you can measure how often before you rely on it, and the same input gets the same answer every time. Once trained, it's also faster and cheaper to run than an LLM, and it does exact math over large datasets.

And for those wary about audit and compliance: the simpler models can show which factors contributed to each answer, and a custom-trained model is small enough to train and run on your own servers, so the data never leaves the building.

## What Does Traditional Machine Learning Do, Again?

A custom-trained model is great for questions like:

- Which of these 300 design conflicts matter? (Categorization)
- Which invoice looks wrong? (Anomaly detection)
- How many hours will this project take? (Forecasting)
- Which past projects resemble the one we're bidding on? (Clustering)
- Which kinds of design conflict usually end in a change order? (Co-occurrence)

## Where LLMs Come In

The drawback of these tools is the manual work they need: labelling datasets, cleaning and transforming training data, and tuning the model's settings. LLMs can now take a first pass at each of those steps. In one study, an LLM [labelled text more accurately than paid crowd workers](https://arxiv.org/abs/2303.15056), at a fraction of the cost. LLM agents can also [find and correct illogical values and outliers in a training dataset](https://arxiv.org/abs/2503.06664), [write new features from the data you already have](https://arxiv.org/abs/2305.03403), and [choose which settings to try next](https://arxiv.org/abs/2402.01881). A recent survey found LLMs being applied at [five stages of building a model](https://arxiv.org/abs/2411.10478), from preparing the data to evaluating the result. None of this is perfect yet: in the data-cleaning study, the LLMs missed errors that span many rows, so a person still needs to check a sample of the work.

Custom-trained models and LLMs work best together. The custom-trained model gives you answers you can measure and audit, and the LLM takes on part of the manual work that used to make these models expensive to build. To find your first use case, look for a recurring organizational decision with documented history, measurable outcomes, and enough complexity that explicit rules alone fall short.

That search is the part I like best.

## Sources

- [ChatGPT outperforms crowd-workers for text-annotation tasks](https://arxiv.org/abs/2303.15056), Fabrizio Gilardi, Meysam Alizadeh and Maël Kubli, *Proceedings of the National Academy of Sciences*, 2023
- [Exploring LLM Agents for Cleaning Tabular Machine Learning Datasets](https://arxiv.org/abs/2503.06664), Tommaso Bendinelli, Artur Dox and Christian Holz, ICLR 2025 Workshop on Foundation Models in the Wild
- [Large Language Models for Automated Data Science: Introducing CAAFE for Context-Aware Automated Feature Engineering](https://arxiv.org/abs/2305.03403), Noah Hollmann, Samuel Müller and Frank Hutter, arXiv, 2023
- [AgentHPO: Large Language Model Agent for Hyper-Parameter Optimization](https://arxiv.org/abs/2402.01881), Siyi Liu, Chen Gao and Yong Li, arXiv, 2024
- [Large Language Models for Constructing and Optimizing Machine Learning Workflows: A Survey](https://arxiv.org/abs/2411.10478), Yang Gu, Hengyu You, Jian Cao, Muran Yu, Haoran Fan and Shiyou Qian, arXiv, 2024
