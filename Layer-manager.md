## PROPS
```jsx
static propTypes = {
  map: PropTypes.shape({}).isRequired,
  plugin: PropTypes.func.isRequired,
  children: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.node),
    PropTypes.node
  ])
};
```

### map
`map` is required. An instance of the map you are using. That means that you shouldn't initialize the layer manager until you have the map ready

### plugin
`plugin` is required. 

### children
`children` is not required. This children should be [Layer components](https://github.com/Vizzuality/layer-manager/wiki/Layer)