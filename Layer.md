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
`opacity` is not required. By default is set to 1

### visibility
`visibility` is not required. By default is set to `true`

### zIndex
`zIndex` is not required.

### params
`params` is not required.

### sqlParams
`sqlParams` is not required.

### decodeParams
`decodeParams` is not required.

### decodeFunction
`decodeFunction` is not required.
