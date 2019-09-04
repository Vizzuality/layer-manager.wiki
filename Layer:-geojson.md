## URL

```
{
  "type": "geojson",
  "body": {
    "url": "http://some-api.com/markers?format=geojson",
    "clusterConfig": {
      "cluster": true,
      "clusterMaxZoom": 14,
      "clusterRadius": 45
    },
    "vectorLayers": [
      {
        "id": "media-clusters",
        "metadata": {
          "position": "top"
        },
        "type": "circle",
        "filter": [
          "has",
          "point_count"
        ],
        "paint": {
          "circle-color": "#FFF",
          "circle-stroke-width": 2,
          "circle-stroke-color": "#CCC",
          "circle-radius": 12
        }
      },
      {
        "id": "media-cluster-count",
        "metadata": {
          "position": "top"
        },
        "type": "symbol",
        "filter": [
          "has",
          "point_count"
        ],
        "layout": {
          "text-allow-overlap": true,
          "text-ignore-placement": true,
          "text-field": "{point_count_abbreviated}",
          "text-size": 12
        }
      },
      {
        "id": "media",
        "metadata": {
          "position": "top"
        },
        "type": "symbol",
        "filter": [
          "!",
          [
            "has",
            "point_count"
          ]
        ],
        "layout": {
          "icon-image": [
            "match",
            [
              "get",
              "type"
            ],
            "image",
            "marker-image",
            "video",
            "marker-video",
            "audio",
            "marker-audio",
            "360",
            "marker-360",
            "marker-image"
          ],
          "icon-allow-overlap": true,
          "icon-ignore-placement": true
        }
      }
    ]
  },
  "params_config": [],
  "sql_config": []
}
```