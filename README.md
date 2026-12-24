# Yet Another Semantic Search

This is a simple collection of scripts that collectively attempts to scrape the target site, and process the data on it, which then later is stored in a Vector DB and later queried, to search in the data.

## Installation

Create a Virtual Environment and run the following:

```bash
pip install -r requirements.txt
```

## Usage

```bash 
python3 crawl.py
python3 pre_processor.py
python3 processor.py
# to begin with embedding with the processed data, run:
python3 embed.py
```

To begin searching in the data:
```bash 
python3 search.py
```
results show the top k relevant results along with the page on which they were found.


## TODO
- [ ] optimize the crawler, remove recursion while crawling the page.
- [ ] clean the fetched data by removing excessive newlines and repetitive texts in it.
- [ ] Implement cache cookie functionality to avoid requesting *hcdn* cookie frequently.

## Technicalities 

`requests` in addition to `curl_cffi` is used to mimic real browser TLS fingerprints

`fastembed` is used to generate vector embeddings, which is then stored into a vector index `faiss` 

for development purposes, JSON file is used to store the intermediate data.
The `test/` folder presents some HTML pages to simply test the embedding and searching.

## License

[MIT](https://choosealicense.com/licenses/mit/)