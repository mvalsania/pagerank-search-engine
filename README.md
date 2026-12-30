# PageRank search engine

A small search engine for a real website's link graph, built on my own implementation of PageRank in PyTorch. It started as a data mining course exercise at Claremont McKenna College; I kept it as a reference for how ranking works under the hood.

## What it does

- **Loads a web graph** from a gzipped CSV of `source,target` links into a sparse matrix.
- **Computes PageRank with the power method**, never building the dense Google matrix, so it scales to large graphs. Dangling nodes and the teleportation term are handled as vector operations.
- **Personalised PageRank:** a query can bias the teleportation vector toward matching pages, which ranks pages by relevance to a topic and not only by overall importance.
- **Filtering:** `--filter_ratio` drops pages that almost every page links to (menus, footers), which otherwise dominate the ranking.
- **Search:** returns the top pages whose URL matches a query, ordered by rank.

## Run

```bash
# overall top pages
python3 pagerank.py --data=data/lawfareblog.csv.gz

# search, with boilerplate pages filtered out
python3 pagerank.py --data=data/lawfareblog.csv.gz --filter_ratio=0.2 --search_query=security

# ranking personalised to a topic
python3 pagerank.py --data=data/lawfareblog.csv.gz --filter_ratio=0.2 --personalization_vector_query=corona
```

Other flags: `--alpha` (damping factor, default 0.85), `--epsilon` (convergence threshold), `--max_iterations`, `--max_results`, `--verbose`.

## Data

- `data/small.csv.gz`: the six-node example graph from the paper *Deeper Inside PageRank*, useful for checking results by hand.
- `data/lawfareblog.csv.gz`: the link structure of lawfareblog.com.

## What it taught me

- Convergence speed depends on the damping factor: a higher `alpha` follows links more faithfully and takes more iterations.
- Raw PageRank mostly rewards site navigation pages; filtering and personalisation are what make the ranking useful.
