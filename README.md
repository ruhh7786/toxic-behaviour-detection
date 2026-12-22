# Detecting Toxic Behaviour in Online Communities

MSc dissertation project (AI for Business Intelligence, University of Leicester, 2026). Grade: 75%.

This project combines **natural language processing** and **social network analysis** to study negative and toxic behaviour in a Reddit gaming community, and tests whether removing a small number of influential negative users can improve the overall tone of the community.

## Dataset

- Source: the Achievement Hunter subreddit, 2014–2022
- 218,475 submissions and comments, of which 197,966 had usable text for sentiment analysis
- The raw data is **not included** in this repository because it contains Reddit usernames. See `data/README.md` for the file structure the notebooks expect.

## Pipeline

| Step | Notebook | What it does |
|---|---|---|
| 1 | `01_sentiment_vader_vs_roberta.ipynb` | Labels every comment with VADER and RoBERTa, compares the two models with Cohen's kappa, and plots sentiment over time |
| 2 | `02_continuous_sentiment_scores.ipynb` | Produces a continuous RoBERTa score (P(positive) − P(negative), from −1 to +1) and builds the reply edge list |
| 3 | `03_network_construction.ipynb` | Builds a weighted directed reply network with NetworkX and exports it for Gephi |
| 4 | `04_intervention_experiment.ipynb` | Scores users on negative sentiment, low post score, eigenvector and betweenness centrality, removes the top 10 and measures the effect |
| 5 | `05_post_intervention_graph.ipynb` | Rebuilds the network after removal and exports it for comparison in Gephi |

Data cleaning, merging and reply mapping were done before step 1. Deleted and removed content was kept and flagged rather than dropped, so that the reply structure of the network stayed intact.

## Key results

- **Model comparison:** VADER and RoBERTa showed only fair agreement (Cohen's kappa = 0.381). VADER labelled much more text as positive, often missing sarcasm, so RoBERTa (`cardiffnlp/twitter-roberta-base-sentiment-latest`) was used for the main analysis.
- **Network structure (Gephi):** a directed reply network of 29,526 users and 156,970 edges with a power-law (scale-free) degree distribution.
- **Communities:** Louvain community detection found 253 communities with a modularity of 0.340, which indicates moderate but clear community structure.
- **Sentiment over time:** negativity rose and positivity fell across 2014–2022, and the community moved from net-positive to net-negative.
- **Intervention:** removing the 10 highest-scoring negative-influential users raised average network sentiment by **6.9%** (0.0211 → 0.0226) while removing only **5.9%** of edges. A further 244 users became disconnected as a result. The gain is real but small, which suggests negativity is spread across the community rather than concentrated in a few accounts.

## Limitations

- Negative sentiment is not the same as toxicity. Friendly banter can score as negative.
- Moderator-removed posts were not used as ground truth for toxicity, because removals also cover spam, off-topic posts and automated moderation.

## Tech stack

Python, pandas, NumPy, SciPy, scikit-learn, Hugging Face Transformers (RoBERTa), PyTorch, vaderSentiment, NetworkX, Matplotlib, Gephi, Google Colab

## How to run

1. Open the notebooks in Google Colab (a GPU runtime is recommended for the RoBERTa steps).
2. Install the requirements: `pip install -r requirements.txt`
3. Upload the CSV file that each notebook asks for (see `data/README.md`), then run the cells in order.

## Author

**Ruhan Ahmed Shaikh**, MSc AI for Business Intelligence (Distinction), University of Leicester
[LinkedIn](https://www.linkedin.com/in/ruhan-ahmed-shaikh-04a075232)
