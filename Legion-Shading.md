```
struct PSFog
{
    vec4 densityParams;                    // vec4(start, end, density, bias)
    vec4 heightPlane;                      // vec4(?)
    vec4 color_and_heightRate;             // vec4(r, g, b, heightRate)
    vec4 heightDensity_and_endColor;       // vec4(heightDensity, r, g, b)
    vec4 sunAngle_and_sunColor;            // vec4(sunAngle, r, g, b)
    vec4 heightColor_and_endFogDistance;   // vec4(r, g, b, endFogDistance)
    vec4 sunPercentage;                    // vec4(?)
};
```

```
struct PSFogTransition
{
    vec4 densityParams;                    // vec4(start, end, density, bias)
    vec4 color;                            // vec4(?)
};
```