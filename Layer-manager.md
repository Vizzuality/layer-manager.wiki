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

## USAGE
```jsx
// layer-manager.js
import React, { PureComponent } from 'react';
import PropTypes from 'prop-types';

import { LayerManager, Layer } from 'layer-manager/dist/components';
import { PluginMapboxGl } from 'layer-manager';

class LayerManagerComponent extends PureComponent {
  static propTypes = {
    map: PropTypes.object,
    layers: PropTypes.array,
    bounds: PropTypes.shape({})
  };

  render() {
    const { map, layers, bounds } = this.props;

    return (
      <LayerManager
        map={map}
        plugin={PluginMapboxGl}
      >
        {!!layers && layers.map((l, i) => {
          return (
            <Layer
              key={l.id}
              {...l}
            />
          )
        })}
      </LayerManager>
    );
  }
}

export default LayerManagerComponent;
```

```jsx
// map.js
<Map>
  {(map) => {
    {/* LAYER MANAGER */}
    <LayerManager map={map} />
  }}
</Map>
```