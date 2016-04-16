# Changelog

This page will describe various API breaking changes as well as detail the migration path to each version.

* Version 2.0
  - `addResponsiveHandlers` was removed (was previously deprecated) in favor of `responsiveStoreEnchaner`. Whereas previously, one would add the event handlers by called `addResponsiveHandler(store)`, now the additional functionaltiy is added to the store through the storeFactory. 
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
        createResponsiveStoreEnhancer({trottleTime: 400}), // used to be createResponsiveStoreEnhancer(400)
        applyMiddlewares(middleware1, middleware2)
    )
)
```
