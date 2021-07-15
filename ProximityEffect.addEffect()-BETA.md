# ProximityEffect.addEffect()

The `addEffect()` method defines a CSS property to be animated, along with the values the property should be through its animation. Properties added with `addEffect()` are added to the effect stack and processed in the order they were added.

> A future update will re-introduce the `params` argument to `addEffect()`, allowing for finer grained, per-property values.

## Basic syntax

```javascript
ProximityEffectInstance.addEffect(property, values[, params]);
```

## Arguments

### `property`

(String or Object)

Defines a single CSS property to be animated. You may specify a string value representing a pre-defined property, or you can provide an object defining your own custom property.

#### Pre-defined properties

The simplest way to add a property to the effect stack is to use one of the pre-defined CSS properties by specifying it's name. These presets are baked in to ProximityEffect, including units, minimum and maximum values and so on.

#### Custom properties

By providing an object as the argument you can define custom CSS rules for ProximityEffect to animate. This has several uses, such as if the property is not already defined as a preset. It is also useful if you need to use a preset property in a way that differs from it's definition, such as using a different unit, for example.

To specify a custom property, the object you provide must contain certain key/value pairs to define the property and how ProximityEffect should handle it. As a bare minimum, the name of the property must be specified, with additional values (such as a unit) being provided as needed.

### `values`

### `params` (optional)

Not yet implemented.