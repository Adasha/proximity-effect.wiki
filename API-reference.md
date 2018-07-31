# Configuring the effect

## ProximityEffect properties

### `ProximityEffect.target`
[Element] A reference to an existing element within the same document scope to read the location of. A value of `null` or `undefined` causes the ProximityEffect instance to track the mouse pointer when calculating distances. If set to any other value the it uses the referenced element's coordinates for its calculations. 

### `ProximityEffect .preventCenterCalculations`
[Boolean] A value of `true` prevents the automatic recalculation of each element's centre point. These are calculated any time the value of `offsetX`, `offsetY` or `jitter` is modified, whenever the affected elements are changed or when the viewport is scrolled or resized. The calculations can be triggered manually by calling `setCenterPoints()`. The default is `false`.

## ProximityEffect methods

### `ProximityEffect.addEffect()`
Adds a new effect to the effect stack.

```javascript
myEffect.addEffect(effectName, nearVal, farVal[, function, rule, unit]);
```
#### Arguments
`addEffect()` takes 3 or 6 arguments. When using the extended syntax `effectName` can be null or empty but the additional 3 arguments are all required.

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
### `attack`
[Number] The attack parameter sets the rate of transition change when the distance value is decreasing (target is moving closer). It is a number from `0` to `1`, where zero indicates no change (effect is frozen) and one indicates the transition is instant. Attack rate is dependent on the refresh rate and is not recommended when using mode `mousemove`.

### `decay`
[Number] The decay parameter sets the rate of transition change when the distance value is increasing (target is moving away). It is a number from `0` to `1`, where zero indicates no change (effect is frozen) and one indicates the transition is instant. Decay rate is dependent on the refresh rate and is not recommended when using mode `mousemove`.

### `threshold`
[Number] Threshold is the radius from the centrepoint where the distance is treated as zero, like a dead zone.

### `runoff`
[Number] Runoff is the distance over which the effect fades from fully near to fully far. Setting `runoff` to `0` behaves similarly to the `:hover` pseudo-class.

### `boundary` (read-only)
[Number] The `boundary` is the sum of `threshold` and `runoff`, i.e. the outermost distance where any effect is active.

### `accuracy`
[Number] A positive integer that affects the accuracy of distance calculations, either for performance or visual reasons. A value of `0` indicates calculations are rounded off, effectively eliminating the tweens entirely. Higher numbers will round the calculations progressively less, smoothing out transitions at the cost of performance. The default is `5` - you are unlikely to see much improvement with anything higher.

### `invert`
[Boolean] `invert` swaps the near and far radii of effect as defined by `runoff` without changing other properties such as `attack` and `decay`.

### `direction`
[String] If `direction` is `horizontal` only the x-axis is used to calculate distances. If `direction` is `vertical` only the y-axis is used. A value of `both` measures the distance in two dimensions.

### `offsetX` and `offsetY`
[Number] The two offset properties shift the centre points of all affected elements from the default calculated point.

### `jitter`
[Number] `jitter` randomises the centre point of each element by the value specified, creating a 'dithered' effect.

## Adding effects
The following CSS rules are currently supported: `opacity`, `transform` (most functions), `filter` (most functions). 