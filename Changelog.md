# Changelog

This page describes various changes in the API as well as the migration path to each version where applicable. 

* Version 3.1
  - Added `performanceMode` to store enhancer factory. See documentation for more details. 

* Version 3.0
  - Added support for non-react environments by moving the StyleSheet higher-order component to `redux-responsive/react`. Removed "orEqual" variations to reduce computations when browser is resizing.

* Version 2.2
  - added "orEqual" variations in responsive state to remove coupling across breakpoints (ie, not having to remember "superLarge" comes right after "larger")
* Version 2.1
  - added StyleSheet higher-order component. See readme for details.

* Version 2.0
  - `addResponsiveHandlers` was removed (previously deprecated) in favor of `responsiveStoreEnchaner`.
  - enhancer factory options are now passed as an object, instead of arguments.
  - Examples:
```javascript
import {responsiveStoreEnhancer} from 'redux-responsive'

// adding the store enhancer to the factory
const store = createStore(
    reducer,
    compose(
        responsiveStoreEnhancer,
        applyMiddlewares(middleware1, middleware2)
    )
)
```
```javascript
// passing configuration options to the factory

import {createResponsiveStoreEnhancer} from 'redux-responsive'

const store = createStore(
    reducer,
    compose(
        createResponsiveStoreEnhancer({throttleTime: 400}), // used to be createResponsiveStoreEnhancer(400)
        applyMiddlewares(middleware1, middleware2)
    )
)
```