Generates emissions related metrics for called resources.

POST /renewable-record-001/_search

```json
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "called": true
          }
        }
      ]
    }
  },
  "aggs": {
    "endpoints": {
      "terms": {
        "field": "resource.keyword"
      },
      "aggs": {
        "regions": {
          "terms": {
            "field": "region.keyword"
          },
          "aggs": {
            "avgEmissions": {
              "avg": {
                "field": "carbon"
              }
            }
          }
        },
        "totalEmissions": {
          "sum": {
            "field": "carbon"
          }
        },
        "avgPower": {
          "avg": {
            "field": "electricity"
          }
        },
        "avgMemory": {
          "avg": {
            "field": "memory_size"
          }
        },
        "avgDuration": {
          "avg": {
            "field": "duration"
          }
        }
      }
    }
  }
}
```