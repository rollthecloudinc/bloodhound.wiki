Given a single region what is the carbon saved by redirecting to a different one.

Given a Elasticsearch index with documents containing region, carbon produced

An API records the region and carbon produced by each api call. It also records the carbon that would be produced in every active region that the service is available. However, each API call will only be sent/handled by the region that will produce the lowest carbon emissions. Given this information I want to know how much carbon has been saved by redirecting requests to the lowest carbon region. The region that will be used for comparison is static like us-east-1. How would I do this in Elasticsearch given this info is recorded into an index?

```json
{
  "size": 0,
  "aggs": {
    "regions": {
      "terms": {
        "field": "region",
        "size": 10
      },
      "aggs": {
        "total_carbon": {
          "sum": {
            "field": "carbon_produced"
          }
        },
        "is_us_east_1": {
          "bucket_selector": {
            "buckets_path": {
              "isUsEast1": "region"
            },
            "script": "params.isUsEast1 == 'us-east-1'"
          }
        }
      }
    },
    "us_east_1_carbon": {
      "filter": {
        "term": {
          "region": "us-east-1"
        }
      },
      "aggs": {
        "total_carbon": {
          "sum": {
            "field": "carbon_produced"
          }
        }
      }
    },
    "calculate_savings": {
      "bucket_script": {
        "buckets_path": {
          "totalCarbonUSEast1": "us_east_1_carbon>total_carbon",
          "totalCarbonRegion": "regions>total_carbon"
        },
        "script": "params.totalCarbonUSEast1 - params.totalCarbonRegion"
      }
    }
  }
}
```