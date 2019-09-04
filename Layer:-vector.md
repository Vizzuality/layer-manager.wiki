## URL
```
{
  "type": "vector",
  "body": {
    "format": "mapbox",
    "maxzoom": 19,
    "minzoom": 2,
    "options": {
      "useCors": true
    },
    "subdomains": "abcd",
    "url": "mapbox://resourcewatch.3259d78x",
    "vectorLayers": [
      {
        "paint": {
          "fill-color": "#fbb685",
          "fill-opacity": 0.7
        },
        "source-layer": "mining_v27022019",
        "type": "fill"
      },
      {
        "paint": {
          "line-color": "#fbb685",
          "line-opacity": 1,
          "line-width": 1
        },
        "source-layer": "mining_v27022019",
        "type": "line"
      }
    ]
  },
  "params_config": [],
  "service": "mapbox"
}
```


## CARTO
```
{
  "account": "wri-01",
  "body": {
    "layers": [
      {
        "options": {
          "cartocss": "#gfw_oil_palm{  polygon-fill: #ee9587;  polygon-opacity: 0.7;  line-color: #ee9587;  line-width: 1;  line-opacity: 1;}",
          "cartocss_version": "2.3.0",
          "sql": "SELECT cartodb_id, the_geom_webmercator, name,company, type, country, area_ha FROM gfw_oil_palm"
        },
        "type": "cartodb"
      }
    ],
    "maxzoom": 19,
    "minzoom": 2,
    "vectorLayers": [
      {
        "paint": {
          "fill-color": "#ee9587",
          "fill-opacity": 0.7
        },
        "source-layer": "layer0",
        "type": "fill"
      }
    ]
  },
  "params_config": [],
  "sql_config": [
    {
      "key": "where",
      "key_params": [
        {
          "key": "country",
          "required": false
        }
      ]
    }
  ]
}
```