## Url
```
{
  "type": "raster",
  "body": {
    "url": "https://staging-api.globalforestwatch.org/v1/layer/77f8671c-5d56-4285-b841-570efbf341ea/tile/gee/{z}/{x}/{y}",
    "maxzoom": 18,
    "minzoom": 3
  },
  "params_config": [],
  "sql_config": []
}
```


## Carto
```
{
  "account": "simbiotica",
  "type": "raster",
  "body": {
    "layers": [
      {
        "options": {
          "cartocss": "#political_bounds {line-color: #bcbcbc;  line-width: 1.5; line-opacity: 1;}",
          "cartocss_version": "2.3.0",
          "sql": "SELECT * FROM ng_political_bounds"
        },
        "type": "cartodb"
      }
    ],
    "maxzoom": 18,
    "minzoom": 3
  },
  "params_config": [],
  "sql_config": []
}
```