This is the layer documentation

## PROPS
```jsx
static propTypes = {
  id: PropTypes.oneOfType([PropTypes.string, PropTypes.number]).isRequired,
  layerType: PropTypes.string.isRequired, 
  provider: PropTypes.string.isRequired, 

  layerConfig: PropTypes.shape({}).isRequired,

  params: PropTypes.shape({}),
  sqlParams: PropTypes.shape({}),
  decodeParams: PropTypes.shape({}),

  opacity: PropTypes.number,
  visibility: PropTypes.bool,
  zIndex: PropTypes.number,

  layerManager: PropTypes.shape({})
};
```

### layerManager
`layerManager` is required. It’s passed automatically from the layer manager to the layer children components. So you DON'T need to do anything.

### id
`id` is required. It will be used to know which layer should be added, removed or updated. It MUST be unique for each layer

### layerType
`layerType` is required. They could be `raster`, `vector` and `geojson`. It’s very important to know that depending on the type the `layerConfig` generated MUST be different. You should also take into account the `provider`. There is one special case that is carto. This behaviour will change in future updates, but for the moment at version 2.0.2 it works like this.

### provider
`provider` is required. It helps Layer Manager to define how it should fetch the layer. Possible options are => `cartodb`, `gee`, `mapbox`

### layerConfig
`layerConfig` is required. It will be used by the layer manager to know how to fetch or handle the current layer.
Check the different types of `layerConfig` depending on the layer type
* [Vector](https://github.com/Vizzuality/layer-manager/wiki/Layer:-vector)
* [Raster](https://github.com/Vizzuality/layer-manager/wiki/Layer:-raster)
* [Geojson](https://github.com/Vizzuality/layer-manager/wiki/Layer:-geojson)

### opacity
`opacity` is not required. By default is set to 1. It could de a number between 0 and 1

### visibility
`visibility` is not required. By default is set to `true`

### zIndex
`zIndex` is not required. By default, it will be `1000 - i`. This means that the order will be done by the current position of the layer. If you want to put something above you only need to set your custom zIndex. Take into account that the higher custom layer will be 1000 by default, so if you want to something above you will need to set a `zIndex` higher than 1000.

## Parametrization
Sometimes you need to parametrize a layer, so it will depend on some values from your application. There are different types. Each of them will cover one different case. If you want to have parameters to be substituted inside your layerConfig remember to put them between brackets. Example: `"https://some-tiles-layer/{{year}}/77f8671c-5d56-4285-b841-570efbf341ea/tile/gee/{z}/{x}/{y}"`

Changing `params` or `sqlParams` will remove and add the layer again.

### params
`params` is not required.

Given this `layerConfig`:
```json
{
  "type": "raster",
  "body": {
    "url": "https://some-tiles-layer/{{year}}/77f8671c-5d56-4285-b841-570efbf341ea/tile/gee/{z}/{x}/{y}"
  },
  "maxzoom": 18,
  "minzoom": 3,
  "params_config": [
    {
      "key": "year",
      "required": true,
      "default": 2001,
      "items": [2001,2002,2003,2004,2005]
    }
  ],
  "sql_config": []
}
```
You should create an object with the keys inside of the `params_config`. This key has a default value, but you can also fill it with some custom values from your app. The result will be:
```js
{
  "year": 2001 // 2001 is the default value, but you can also have your year stored in your app
}
```

### sqlParams
`sqlParams` is not required.

Given this `layerConfig`:
```json
{
  "body": {
    "use_cors": false,
    "url": "https://wri-rw.carto.com/api/v2/sql?q=with s as (SELECT iso, region, value, commodity FROM combined01_prepared {{where}} and impactparameter='Food Demand' and scenario='SSP2-MIRO' and iso is not null and commodity <> 'All Cereals' and commodity <> 'All Pulses' ), r as (SELECT iso, region, sum(value) as value FROM s group by iso, region), d as (SELECT centroid as geometry, iso, value, region FROM impact_regions_159 t inner join r on new_region=iso) select json_build_object('type','FeatureCollection','features',json_agg(json_build_object('geometry',cast(geometry as json),'properties', json_build_object('value',value,'country',region,'iso',iso, 'unit', 'thousand metric tons'),'type','Feature'))) as data from d"
  },
  "sql_config": [
    {
      "key_params": [
        {
          "required": true,
          "key": "year",
          "default": 2018
        },
        {
          "required": false,
          "key": "commodity"
        }
      ],
      "key": "where"
    }
  ],
  "params_config": [],
  "type": "raster"
}
```
You should create an object with the keys inside of the `sql_config`. The first level MUST be always one of these keys: `where` or `and` (It depends on where the query lives). Then it's the same process as the `params` one with one exception, you could have not required params. In the end, we are building custom SQL queries depending on one object called `sqlParams`

The result could be this:
```js
{
  "where": {
    "year": 2018 // 2018 is the default value, but you can also have your year stored in your app
  }
}
```
Or this one:
```js
{
  "where": {
    "year": 2018 // 2018 is the default value, but you can also have your year stored in your app
    "commodity": "rice"
  }
}
```

## Decoding
### decodeParams
`decodeParams` is not required.

### decodeFunction
`decodeFunction` is not required.
