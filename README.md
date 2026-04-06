# UP42 Sentinel-2 Deforestation Prototype

This repository contains a prototype workflow for searching, ordering, retrieving and processing Sentinel-2 imagery via the UP42 API.

The workflow is designed as an end-to-end pipeline, linking scene selection, order management and delivery retrieval through stored order records. It uses two representative timestamps to demonstrate a minimal change detection approach for forest loss.

## Workflow

1. Search for Sentinel-2 scenes over a defined AOI
2. Order selected scenes via the UP42 API  
3. Download scenes  
4. Explore metadata with STAC API
5. Prepare files
6. Compute NDVI
7. Apply threshold-based forest classification  
8. Derive forest loss between two timestamps  

## Structure

- `deforestation_prototype.ipynb` – main workflow  
- `requirements.txt` – minimal dependencies  
- generated folders (ignored):
  - `preview_images/`  
  - `original_zipped_deliveries/`  
  - `unzipped_deliveries/`  
  - `outputs/`  
  
## Setup
Install dependencies:

```bash
pip install -r requirements.txt
```

## Authentication

Authentication requires a valid UP42 credentials file located at:
```bash
~/.up42/credentials.json
```