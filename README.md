<p align="center">
  <a href="https://scrapfly.io/scrapers/tripadvisor"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Tripadvisor Scraper for Python. Hotels and destination search." width="100%">
  </picture></a>
</p>

# Tripadvisor Scraper for Python

Look up the destination with `scrape_location_data` or pass a search URL directly to `scrape_search`. Use `scrape_hotel` for a particular property.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-tripadvisor) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/tripadvisor-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [tripadvisor.py](tripadvisor.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_hotel` | `url` | `max_review_pages` |
| `scrape_location_data` | `query` | None |
| `scrape_search` | `search_url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_location_data '{"query": "QUERY"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_location_data`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "localizedName": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "HOTELS_URL": {"type": ["string", "null"]},
      "ATTRACTIONS_URL": {"type": ["string", "null"]},
      "RESTAURANTS_URL": {"type": ["string", "null"]},
      "placeType": {"type": ["string", "null"]},
      "latitude": {"type": ["number", "null"]},
      "longitude": {"type": ["number", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_hotel</code> · basic_data, description, featues, reviews</summary>

The parser spells the amenities field `featues`.

```json
{
  "type": "object",
  "properties": {
    "basic_data": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "url": {"type": "string"},
        "image": {"type": "string"},
        "priceRange": {"type": "string"}
      }
    },
    "description": {"type": "string"},
    "featues": {"type": "array", "items": {"type": "string"}},
    "reviews": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": {"type": "string"},
          "text": {"type": "string"},
          "rate": {"type": "number"},
          "tripDate": {"type": "string"},
          "tripType": {"type": "string"},
          "ownerResponse": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · url, name</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {"url": {"type": "string"}, "name": {"type": "string"}}
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/tripadvisor-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
