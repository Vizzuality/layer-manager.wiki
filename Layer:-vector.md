Vector tiles can come from two sources => **CartoDB** and **Mapbox**. They both use the same [Mapbox spec](https://docs.mapbox.com/mapbox-gl-js/style-spec/?utm_medium=sem&utm_source=google&utm_campaign=sem|google|brand|chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&utm_term=brand&utm_content=chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&gclid=CjwKCAiA58fvBRAzEiwAQW-hzVzTrBLk-1yL0afZ3NwljNFGOY2X9pQT0uwQddFVpJyewCaXZ1FZvxoC4KAQAvD_BwE#layers) for styling. This spec has a powerful thing called [expressions](https://docs.mapbox.com/mapbox-gl-js/style-spec/?utm_medium=sem&utm_source=google&utm_campaign=sem|google|brand|chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&utm_term=brand&utm_content=chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&gclid=CjwKCAiA58fvBRAzEiwAQW-hzVzTrBLk-1yL0afZ3NwljNFGOY2X9pQT0uwQddFVpJyewCaXZ1FZvxoC4KAQAvD_BwE#expressions) for some properties. Thanks to that you can some data driven properties depending on several things (i.e: different sizes of a circle depending on the zoom, different colors depending on the category, different set of geometries depending on zoom)

Everything that is inside `body` are attributes that depends on the provider but the `vectorLayers` one. This one is used for styling by using [Mapbox spec](https://docs.mapbox.com/mapbox-gl-js/style-spec/?utm_medium=sem&utm_source=google&utm_campaign=sem|google|brand|chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&utm_term=brand&utm_content=chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&gclid=CjwKCAiA58fvBRAzEiwAQW-hzVzTrBLk-1yL0afZ3NwljNFGOY2X9pQT0uwQddFVpJyewCaXZ1FZvxoC4KAQAvD_BwE#layers)

Sources:
- [Carto Maps API](https://carto.com/developers/maps-api/)
- [Mapbox Vector Tiles](https://docs.mapbox.com/vector-tiles/reference/?utm_medium=sem&utm_source=google&utm_campaign=sem|google|brand|chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&utm_term=brand&utm_content=chko-googlesearch-pr01-dynamicsearchcampaign-nb.broad-all-landingpage-search&gclid=CjwKCAiA58fvBRAzEiwAQW-hzRwxpaZKHu6YlHYh36aVRRlB4_cQTg5sh_RCeXzMWLl0nvtKaO05NxoCgNQQAvD_BwE)


## MAPBOX LAYER CONFIG
- **url**: use this formula => `mapbox://{tilesetId}`. You can copy the tilesetId from Mapbox studio.
- **source-layer**: You should know which layer of the tileset you want to style and copy the slug associated with it.

```json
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
  "params_config": []
}
```


## CARTO LAYER CONFIG
Check 
- **layers**: check [Carto Anonymous MAPS API](https://carto.com/developers/maps-api/guides/anonymous-maps/)
- **source-layer**: It will always be "layer0"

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
  "sql_config": []
}
```