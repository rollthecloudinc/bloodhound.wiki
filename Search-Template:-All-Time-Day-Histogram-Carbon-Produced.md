Generates the amount of carbon produced each day.

* hedged = true
  * Request passed through climate aware proxy and was delegated to lowest carbon available region for the service called.
* called = true
  * Document represents the actual call since placeholders docs exist to cover other regions. This is done to calculate carbon saved, etc.
* should include organization.keyword filter for carbon produced per org.

POST /renewable-record-001/_search
```json
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "hedged": true
          }
        },
          {
          "term": {
            "called": true
          }
        }
      ]
    }
  },
  "aggs": {
    "dayHistogram": {
      "date_histogram": {
        "field": "created_date",
        "interval": "day"
      },
      "aggs": {
        "regions": {
          "terms": {
            "field": "region.keyword"
          },
          "aggs": {
            "avgIntensity": {
              "avg": {
                "field": "intensity"
              }
            }
          }
        }
      }
    }
  }
}
```