# Structs

## PSFog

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

## PSFogTransition

```
struct PSFogTransition
{
    vec4 densityParams;                    // vec4(start, end, density, bias)
    vec4 color;                            // vec4(?)
};
```

# Vertex Shaders

## MapObjDiffuse_T1

Permutation 36

```glsl
#version 150

#extension GL_ARB_separate_shader_objects : require
#extension GL_ARB_explicit_attrib_location : require

layout(location = 0) in vec3 in_pos; // Binding: 0
layout(location = 3) in vec3 in_normal; // Binding: 3
layout(location = 4) in vec4 in_col0; // Binding: 4
layout(location = 6) in vec2 in_tc0; // Binding: 6

layout(location = 1) out vec4 out_col0; // Binding: 1
layout(location = 2) out vec4 out_vpos; // Binding: 2
layout(location = 3) out vec3 out_vnrml; // Binding: 3
layout(location = 4) out vec2 out_tc0; // Binding: 4

layout(std140) uniform vs_cb0 // Size: 3264
{
    mat4x4 vc_projection; // Offset: 0
    mat2x4 vc_texTransform[2]; // Offset: 4
    vec4 v_padding8[4]; // Offset: 8
    mat3x4 vc_worldView[64]; // Offset: 12
};

out gl_PerVertex
{
    vec4 gl_Position;
};

void main()
{
    // Block 480
    vec4 t409 = vec4(in_pos, 1.0);

    vec3 position_410 = (t409 * vc_worldView[0]);

    mat3x3 t417 = mat3x3(
        vc_worldView[0][0].xyz, 
        vc_worldView[0][1].xyz, 
        vc_worldView[0][2].xyz);

    out_col0 = vec4(in_col0.xyz, 1.0);

    out_vpos = vec4(position_410, 1.0 - in_col0.w);

    vec3 normal_420 = normalize((in_normal * t417));
    out_vnrml = normal_420;

    vec4 t442 = vec4(in_tc0, 0.0, 1.0);
    out_tc0 = (t442 * vc_texTransform[0]);

    vec4 t428 = vec4(position_410, 1.0);
    gl_Position = (t428 * vc_projection);
    gl_Position.y *= -1.0;
}
```