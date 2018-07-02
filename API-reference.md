# Params object
```javascript
ParamsObject = {
    attack: [0>1],
    decay: [0>1],
    threshold: [>=0],
    runoff: [>=0],
    direction: "horizontal | vertical | both"
}
```
## `attack`
The attack parameter sets the rate of transition change when the distance value is decreasing (mouse is moving closer). It is a number from zero to one, where zero indicates no change (effect is frozen) and one indicates the transition is instant. Attack rate is dependent on the refresh rate and is not recommended when using mode `mousemove`.

## `decay`
The decay parameter sets the rate of transition change when the distance value is increasing (mouse is moving away). It is a number from zero to one, where zero indicates no change (effect is frozen) and one indicates the transition is instant. Decay rate is dependent on the refresh rate and is not recommended when using mode `mousemove`.

