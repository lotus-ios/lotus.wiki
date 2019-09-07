# Contents
* [Usage](#usage)
* [Groups](#groups)
* [Sequences](#sequences)
* [AnimationMaker attributes](#animationmaker_attributes)
* [Customization](#customization)
* [Easing and timing functions](#easing_and_timing_functions)

# Usage
Lotus is designed to remove redundant routine code. Also its API is very simple. For example, we want to rotate square layer clockwise:
```Swift
let square = CALayer()
square.frame = CGRect(x: 0.0, y: 0.0, width: 100.0, height: 100.0)
view.layer.addSublayer(square)

square.lotus.runAnimation { make in
    make.rotation.to(2.0 * .pi)
}
```

Also you can omit using `make`:
```Swift
square.lotus.runAnimation {
    $0.rotation.to(2.0 * .pi)
}
```

# Groups
With help of Lotus you can create groups of animation which would execute in parallel:
```Swift
square.lotus.runAnimation { make in
    make.opacity.to(1.0).during(1.0)
    make.rotation.to(2.0 * .pi).delay(1.0)
}
```
**Note:** duration of whole group is set up from animation which has the longest timing in sum (delay + duration)

# Sequences
Also Lotus can create not only animation groups, but sequences too. Let's rotate our square layer clockwise and then move it above:
```Swift
square.lotus.runAnimation { make in
    make.rotation.to(2.0 * .pi)
}.then { make in
    make.motion(.vertical).to(-100.0)
}
```
**Note:** next group in sequence will execute after previous one would finish.

# AnimationMaker attributes
You can animate various properties of your `CALayer`. Find them in table below:

| AnimationMaker attribute | CALayer attribute        |
|--------------------------|--------------------------|
| motion                   | layer.position           |
| motion(.vertical)        | layer.position.y         |
| motion(.horizontal)      | layer.position.x         |
| scale                    | layer.transform.scale    |
| scale(.width)            | layer.transform.scale.x  |
| scale(.height)           | layer.transform.scale.y  |
| opacity                  | layer.opacity            |
| rotation                 | layer.transform.rotation |

# Customization
Lotus helps you to customize your animations without any routine code. It's so simple and can be read as sentence:

> I want to **make 30 degrees rotation**  animation **during 3** seconds with **ease inOutElastic**.
```Swift
square.lotus.runAnimation { make in
    make.rotation.to(30.0 * .pi / 180.0).during(3.0).ease(.inOutElastic)
}
```

After you chosen necessary property to animate you need to set its new value:
`make.scaling.to(AnimationValue)`, where `AnimationValue` could be any from list:
* `Int`
* `UIInt`
* `Float`
* `Double`
* `CGFloat`
* `CGSize`
* `CGPoint`

**Note:** make sure that your animatable property is able to process chosen type, for example: `opacity` can't be set with `CGPoint`

If you want to change duration of animation use `.duration(AnimationValue)` method. Default duration of animation is 0.3 seconds.
```Swift
square.lotus.runAnimation { make in
    make.opacity.to(0.0).during(0.75)
}
```

Also it's so easy to change delay of animation, just call same named method `.delay(AnimationValue)`. By default delay is 0.
```Swift
square.lotus.runAnimation { make in
    make.motion(.horizontal).to(100.0).delay(2.0)
}
```

And you even can combine and arrange in any order all animation settings, it will not affect on result:
```Swift
make.scaling.to(2.0).duration(0.5).delay(1.5).ease(.inSine) // Prefer this one
make.scaling.to(2.0).delay(1.5).duration(0.5).ease(.inSine)
make.scaling.to(2.0).ease(.inSine).delay(1.5).duration(0.5)
make.scaling.to(2.0).delay(1.5).ease(.inSine).duration(0.5)
// ...
```

# Easing and timing functions
Your animation can also be more flexible and smooth with help of timing functions, just edit your animation with calling `.ease(EasingType)` method:
```Swift
square.lotus.runAnimation { make in
    make.scale.to(2.0).ease(.outElastic)
}
```

List of all accessible easings is displayed below:

| Easing function  | EasingType   | Preview |
|------------------|--------------|---------|
| linear           | linear       |         |
| easeIn           | defaultIn    |         |
| easeOut          | defaultOut   |         |
| easeInEaseOut    | defaultInOut |         |
| easeInSine       | inSine       |         |
| easeOutSine      | outSine      |         |
| easeInOutSine    | inOutSine    |         |
| easeInQuad       | inQuad       |         |
| easeOutQuad      | outQuad      |         |
| easeInOutQuad    | inOutQuad    |         |
| easeInCubic      | inCubic      |         |
| easeOutCubic     | outCubic     |         |
| easeInOutCubic   | inOutCubic   |         |
| easeInQuart      | inQuart      |         |
| easeOutQuart     | outQuart     |         |
| easeInOutQuart   | inOutQuart   |         |
| easeInQuint      | inQuint      |         |
| easeOutQuint     | outQuint     |         |
| easeInOutQuint   | inOutQuint   |         |
| easeInExpo       | inExpo       |         |
| easeOutExpo      | outExpo      |         |
| easeInOutExpo    | inOutExpo    |         |
| easeInCirc       | inCirc       |         |
| easeOutCirc      | outCirc      |         |
| easeInOutCirc    | inOutCirc    |         |
| easeInBack       | inBack       |         |
| easeOutBack      | outBack      |         |
| easeInOutBack    | inOutBack    |         |
| easeInElastic    | inElastic    |         |
| easeOutElastic   | outElastic   |         |
| easeInOutElastic | inOutElastic |         |

If you haven't found your favorite easing -- it's not a problem! You can use `.custom(CAMediaTimingFunction)` type to set up your own timing function:
```Swift
square.lotus.runAnimation { make in
    make.scale.to(2.0).ease(.custom(CAMediaTimingFunction(controlPoints: 0.32, 0.24, 0.2, 0.09)))
}
```