This is the layer documentation

## PROPS
```jsx
static propTypes = {
  id: PropTypes.oneOfType([PropTypes.string, PropTypes.number]).isRequired,

  layerConfig: PropTypes.shape({}).isRequired,
  provider: PropTypes.string.isRequired, 

  params: PropTypes.shape({}),
  sqlParams: PropTypes.shape({}),
  decodeParams: PropTypes.shape({}),

  opacity: PropTypes.number,
  visibility: PropTypes.bool,
  zIndex: PropTypes.number,

  layerManager: PropTypes.shape({})
};
```

### id
`id` is required. It will be used to know which layer should be added, removed or updated. It MUST be unique for each layer

### layerConfig
`layerConfig` is required. It will be used by the layer manager to know how to fetch or handle the current layer.
Check the different types of `layerConfig` depending on the layer type
* [Geojson](https://github.com/Vizzuality/layer-manager/wiki/Layer:-geojson)
* [Raster](https://github.com/Vizzuality/layer-manager/wiki/Layer:-raster)
* [Vector](https://github.com/Vizzuality/layer-manager/wiki/Layer:-vector)

### provider
`provider` is required.

### opacity
`opacity` is not required. By default is set to 1. It could de a number between 0 and 1

### visibility
`visibility` is not required. By default is set to `true`

### zIndex
`zIndex` is not required. By default, it will be `1000 - i`. This means that the order will be done by the current position of the layer. If you want to put something above you only need to set your custom zIndex. Take into account that the higher custom layer will be 1000 by default, so if you want to something above you will need to set a `zIndex` higher than 1000.

## Params and decoding
Sometimes you need to parametrize a layer, so it will depend on some values from your application. There are different types. Each of them will cover one different case. 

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

### decodeParams
`decodeParams` is not required.

### decodeFunction
`decodeFunction` is not required.
