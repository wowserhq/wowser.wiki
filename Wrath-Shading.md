# Fog

The following information was partially determined by reversing the client, and its accuracy has been checked against the actual WotLK client.

## Fog Uniforms

In the WotLK client, when using D3D9 mode, fog is computed using two uniforms:

* `fogParams` - a `vec4` on the vertex shader
* `fogColor` - a `vec4` on the pixel shader

`fogParams` is broken down like so:

```
fogParams.x = -(1.0 / (fogEnd - fogStart));
fogParams.y = (1.0 / (fogEnd - fogStart)) * fogEnd;
fogParams.z = <unknown, often 1.0>;
fogParams.w = <likely unused>;
```

The values for `fogEnd` and `fogStart` come from area lights. Area lights are the lighting values and colors found in Light.dbc, LightParams.dbc, LightIntBand.dbc, and LightFloatBand.dbc.

* `fogEnd` is found directly in LightFloatBand.dbc
* `fogScalar` is found directly in LightFloatBand.dbc
* `fogStart` is `fogEnd * fogScalar`

Please note that `fogScalar` can be negative, and, indeed, often is negative in the LightFloatBand.dbc entries used by the WotLK client.

`fogColor` is broken down like so:

```
fogColor.r;
fogColor.g;
fogColor.b;
fogColor.a;
```

## Fog Vertex Shading

In WotLK, the vertex shader is responsible for computing the fog factor, a value between 0.0 and 1.0 representing the amount of fog that should be added to the final color in the pixel shader.

The fog vertex shading logic looks like this:

```
// Distance between vertex and camera
float cameraDistance = length(modelViewMatrix * vec4(position, 1.0));

float f1 = (cameraDistance * fogParams.x) + fogParams.y;
float f2 = max(f1, 0.0);
float f3 = pow(f2, fogParams.z);
float f4 = min(f3, fogParams.y);

float fogFactor = 1.0 - f4;
```

## Fog Pixel Shading

In WotLK, the pixel shader is responsible for mixing the fog color with the shaded pixel color. It does so by using the fog factor computed in the vertex shader.

The fog pixel shading logic looks like this:

```
result.rgb = mix(result.rgb, fogColor.rgb, fogFactor);
```