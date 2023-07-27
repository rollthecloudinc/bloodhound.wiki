https://github.com/rollthecloudinc/bloodhound/issues/20

By hour each regions average grid intensity.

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
    "hourHistogram": {
      "date_histogram": {
        "field": "created_date",
        "interval": "hour"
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