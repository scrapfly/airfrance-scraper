<p align="center">
  <a href="https://scrapfly.io/scrapers/airfrance"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Air France Scraper for Python. Round-trip flight offers." width="100%">
  </picture></a>
</p>

# Air France Scraper for Python

Give `scrape_flights` an origin, a destination and both travel dates. This function runs synchronously.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-air-france-flights) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/airfrance-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [airfrance.py](airfrance.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_flights` | `origin`, `destination`, `departure_date`, `return_date` | `max_retries` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_flights '{"origin": "ORIGIN", "destination": "DESTINATION", "departure_date": "DEPARTURE_DATE", "return_date": "RETURN_DATE"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

This JSON Schema lists common fields. A page may omit some of them.

### `scrape_flights`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "airline": {"type": "string"},
      "flight_number": {"type": "string"},
      "departure_time": {"type": "string"},
      "departure_airport": {"type": "string"},
      "arrival_time": {"type": "string"},
      "arrival_airport": {"type": "string"},
      "arrives_next_days": {"type": "integer"},
      "duration_minutes": {"type": ["integer", "null"]},
      "stops": {"type": "integer"},
      "layovers": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "airport": {"type": "string"},
            "duration_minutes": {"type": ["integer", "null"]}
          }
        }
      },
      "price": {"type": ["string", "null"]},
      "currency": {"type": "string"},
      "cabin_class": {"type": "string"},
      "seats_available": {"type": ["integer", "null"]},
      "is_promo": {"type": "boolean"},
      "promo_title": {"type": ["string", "null"]},
      "has_special_fare": {"type": "boolean"},
      "seat_map_eligible": {"type": "boolean"},
      "plane_model": {"type": "string"},
      "co2_kg": {"type": "integer"},
      "airport_change_warning": {"type": ["array", "null"], "items": {"type": "string"}}
    }
  }
}
```

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/airfrance-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
