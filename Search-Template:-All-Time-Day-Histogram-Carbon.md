This search query will generate the amount of carbon produced each day.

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
        "totalCarbon": {
          "sum": {
            "field": "carbon"
          }
        }
      }
    }
  }
}
```