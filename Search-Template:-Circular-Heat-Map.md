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

Above doesn't work. This is slow as shit though…

POST /renewable-record-001/_search
```json
{
  "size": 0,
  "_source": false,
  "query": {
    "match_all": {}
   },
  "aggs": {
    "hours": {
            "terms" : {
                "script" : {
                    "source": "doc['created_date'].size() == 0 ? 0 : doc['created_date'].value.getHour()",
                    "lang": "painless"
                }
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

We can just use energy-grid-carbon-intensity-001 index instead for this data. Going to be much quicker to.