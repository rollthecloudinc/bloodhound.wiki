https://github.com/rollthecloudinc/bloodhound/issues/20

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