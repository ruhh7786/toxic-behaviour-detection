# Data

The data files are not included because they contain Reddit usernames.

The notebooks expect these CSV files:

| File | Used by | Contents |
|---|---|---|
| `achievement_hunter_nlp_ready.csv` | 01 | Cleaned posts and comments with `id`, `text_clean`, `usable_for_nlp` and `datetime` columns |
| `achievement_hunter_sentiment.csv` | 02 | Output of notebook 01, with VADER and RoBERTa labels |
| `achievement_hunter_edges.csv` | 03, 04 | Reply edges with `source_author`, `target_author`, `Sentiment` and `Score` columns |
| `edges_AFTER_removal.csv` | 05 | Output of notebook 04 |
