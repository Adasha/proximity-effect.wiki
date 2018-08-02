# Configuring the effect

## ProximityEffect properties

### `ProximityEffect.target`
__[Element]__ A reference to an existing element within the same document scope to read the location of. A value of `null` or `undefined` causes the ProximityEffect instance to track the mouse pointer when calculating distances. If set to any other value the it uses the referenced element's coordinates for its calculations. 

### `ProximityEffect.preventCenterCalculations`
__[Boolean]__ A value of `true` prevents the automatic recalculation of each element's centre point. These are calculated any time the value of `offsetX`, `offsetY` or `jitter` is modified, whenever the affected elements are changed or when the viewport is scrolled or resized. The calculations can be triggered manually by calling `setCenterPoints()`. The default is `false`.

## ProximityEffect methods

### `ProximityEffect.addEffect()`
Adds a new effect to the effect stack.

```javascript
myEffect.addEffect(effectName, nearVal, farVal[, rule, func, unit]);
```
#### Arguments
`addEffect()` takes 3 or 6 arguments. When using the extended syntax `effectName` can be null or empty but the additional 3 arguments are all required.

* `effectName` __[String]__ The name of a valid, [natively supported effect](#supported-effects). If using extended syntax this argument is ignored.
* `nearVal` __[Number]__ The effect's value when the target is closest to an element.
* `farVal` __[Number]__ The effect's value when the target is furthest from an element.
* `rule` __[String]__ The name of a custom CSS rule.
* `func` __[String]__ The name of a CSS function, used in cases where the CSS rule has multiple styles (e.g. transform, filter). Leave as undefined or null if the CSS rule is simple.
* `unit` __[String]__ The CSS unit to apply to the calculated value.

#### Returns
Nothing.


### `ProximityEffect.setCenterPoints()`

## Params object
```javascript
ParamsObject = {
    attack: [0>1],
    decay: [0>1],
    threshold: [>=0],
    runoff: [>=0],
    accuracy : [>=0],
    invert: true | false,
    offsetX: [<>0],
    offsetY: [<>0],
    jitter: [>=0],
    direction: "horizontal | vertical | both"
}
```
### `attack` & `decay`
__[Number]__ The attack and decay parameters set the rate of transition change when the distance value is decreasing (attack - target is moving closer) or increasing (decay - target is moving away). It is a number from `0` to `1`, where zero indicates no change (effect is frozen) and one indicates the transition is instant. Attack/decay rate is dependent on the refresh rate and is not recommended when using mode `mousemove`.

### `threshold`
__[Number]__ Threshold is the radius from the centrepoint where the distance is treated as zero, like a dead zone.

### `runoff`
__[Number]__ Runoff is the distance over which the effect fades from fully near to fully far. Setting `runoff` to `0` behaves similarly to the `:hover` pseudo-class.

### `boundary` (read-only)
__[Number]__ The `boundary` is the sum of `threshold` and `runoff`, i.e. the outermost distance where any effect is active.

### `accuracy`
__[Number]__ A positive integer that affects the accuracy of distance calculations, either for performance or visual reasons. A value of `0` indicates calculations are rounded off, effectively eliminating the tweens entirely. Higher numbers will round the calculations progressively less, smoothing out transitions at the cost of performance. The default is `5` - you are unlikely to see much improvement with anything higher.

### `reverse`
__[Boolean]__ `reverse` swaps the near and far radii of effect as defined by `runoff` without changing other properties such as `attack` and `decay`.

### `direction`
__[String]__ If `direction` is `horizontal` only the x-axis is used to calculate distances. If `direction` is `vertical` only the y-axis is used. A value of `both` measures the distance in two dimensions.

### `offsetX` and `offsetY`
__[Number]__ The two offset properties shift the centre points of all affected elements from the default calculated point.

### `jitter`
__[Number]__ `jitter` randomises the centre point of each element by the value specified, creating a 'dithered' effect.

## Supported effects
The following CSS rules are directly supported:

### `transform`
`translateX` [unit: `px`],  
`translateY` [unit: `px`],  
`translateZ` [unit: `px`],  
`rotate`     [unit: `deg`],  
`rotateX`    [unit: `deg`],  
`rotateY`    [unit: `deg`],  
`rotateZ`    [unit: `deg`],  
`scale`,  
`scaleX`,  
`scaleY`,  
`scaleZ`,  
`skewX`      [unit: `deg`],  
`skewY`      [unit: `deg`]

### `filter`
`blur`       [unit: `px`],  
`brightness` [unit: `%`],  
`contrast`   [unit: `%`],  
`grayscale`  [unit: `%`],  
`hueRotate`  [unit: `deg`],  
`invert`     [unit: `%`],  
<del>`opacity`</del> _disabled in favour of simple `opacity` for now_,  
`saturate`   [unit: `%`],  
`sepia`      [unit: `%`],  

### other
`opacity`

Any other single, numeric CSS value can be added using the extended syntax.