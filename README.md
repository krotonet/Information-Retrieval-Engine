# Information Retrieval Engine

A Wikipedia search engine built with Python and Flask. It searches inverted indexes over article body text, titles, and anchor text, and ranks results by combining TF-IDF cosine similarity with PageRank and page-view signals.

## How it works

- Inverted indexes for body, title, and anchor text are stored in Google Cloud Storage and read by the search backend.
- Queries are tokenized and normalized with NLTK stopword removal and stemming.
- Query expansion uses a gensim Word2Vec model to add related terms for the main search endpoint.
- Body search scores documents with TF-IDF cosine similarity, blended with PageRank and page-view signals.
- Title and anchor searches match query terms against their respective inverted indexes.

## API endpoints

The Flask application in `search_frontend.py` exposes:

| Endpoint | Purpose |
| --- | --- |
| `/search` | Main search over body, title, and anchor text, with Word2Vec query expansion |
| `/search_body` | Search article body text |
| `/search_title` | Search article titles |
| `/search_anchor` | Search anchor text |
| `/get_pagerank` | Return PageRank values for the requested document IDs |
| `/get_pageview` | Return page-view values for the requested document IDs |

Search endpoints accept a `query` parameter and return ranked results as JSON.

## Project structure

- `search_frontend.py` - Flask routes for the search API.
- `search_backend.py` - Index loading, query processing, query expansion, and ranking.
- `inverted_index_gcp.py` - Inverted index implementation backed by Google Cloud Storage.
- `testings.py` - Evaluation code, including MAP@40 scoring.
- `startup_script.sh` and `run_frontend_in_gcp.sh` - Google Cloud Platform virtual machine deployment scripts.

## Configuration

The backend expects the Word2Vec model, inverted-index posting files, and supporting pickle files (document lengths, titles, PageRank, and page views) in a data directory. Set the `SEARCH_DATA_DIR` environment variable to that directory before running the backend; it defaults to the current directory.

## Evaluation

`testings.py` evaluates ranked results against known relevant documents using MAP@40.
