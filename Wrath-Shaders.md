This page includes the most basic permute of every shader present in 3.3.5a.

Note that the D3D9 shaders (SM3) still include fog logic in the most basic permute. OpenGL shaders (ARBFP1) do not.

# M2 Pixel Shaders

## Buffer Format

* `c0`: ?
* `c1`: ?
* `c2`: `vec4(fogColor.rgb, unk)`

## Combiners_Opaque

### OpenGL

```
!!ARBfp1.0
OPTION ARB_fog_linear;

TEMP R0;
TEX R0.xyz, fragment.texcoord[0], texture[0], 2D;
MUL result.color.xyz, R0, fragment.color.primary;
MOV result.color.w, fragment.color.primary;
END
```

## Combiners_Mod

### Direct3D 9

```
ps_3_0
dcl_color v0
dcl_texcoord v1.xy
dcl_fog v2.x
dcl_2d s0
texld r0, v1, s0
mul oC0.w, r0.w, v0.w
mad r0.xyz, r0, v0, -c2
mad oC0.xyz, v2.x, r0, c2
```

### OpenGL

```
!!ARBfp1.0
OPTION ARB_fog_linear;

TEMP R0;
TEX R0, fragment.texcoord[0], texture[0], 2D;
MUL result.color, R0, fragment.color.primary;
END
```

## Combiners_Add

### OpenGL

```
!!ARBfp1.0
OPTION ARB_fog_linear;

TEMP R0;
TEX R0, fragment.texcoord[0], texture[0], 2D;
ADD result.color, fragment.color.primary, R0;
END
```

## Combiners_Opaque_Mod2x

### OpenGL

```
!!ARBfp1.0
OPTION ARB_fog_linear;

PARAM c[1] = { { 2 } };
TEMP R0;
TEMP R1;
TEX R0, fragment.texcoord[1], texture[1], 2D;
TEX R1.xyz, fragment.texcoord[0], texture[0], 2D;
MUL R0.xyz, R1, R0;
MUL R0.xyz, R0, fragment.color.primary;
MUL R0.w, R0, fragment.color.primary;
MUL result.color.xyz, R0, c[0].x;
MUL result.color.w, R0, c[0].x;
END
```

## Combiners_Mod_Add

### Direct3D 9

```
ps_3_0
dcl_color v0
dcl_texcoord v1.xy
dcl_texcoord1 v2.xy
dcl_fog v3.x
dcl_2d s0
dcl_2d s1
texld r0, v1, s0
texld r1, v2, s1
mad oC0.w, v0.w, r0.w, r1.w
mad r0.xyz, v0, r0, r1
add r0.xyz, r0, -c2
mad oC0.xyz, v3.x, r0, c2
```

### OpenGL

```
!!ARBfp1.0
OPTION ARB_fog_linear;

TEMP R0;
TEMP R1;
TEX R1, fragment.texcoord[1], texture[1], 2D;
TEX R0, fragment.texcoord[0], texture[0], 2D;
MAD result.color, R0, fragment.color.primary, R1;
END
```

## Combiners_Mod_Mod2x

### Direct3D 9

```
ps_3_0
def c0, 0, 0, 0, 0
dcl_color v0
dcl_texcoord v1.xy
dcl_texcoord1 v2.xy
dcl_fog v3.x
dcl_2d s0
dcl_2d s1
texld r0, v1, s0
mul r0.w, r0.w, v0.w
texld r1, v2, s1
dp2add oC0.w, r0.w, r1.w, c0.x
mul r0.xyz, r0, r1
add r0.xyz, r0, r0
mad r0.xyz, r0, v0, -c2
mad oC0.xyz, v3.x, r0, c2
```

### OpenGL

```
!!ARBfp1.0
OPTION ARB_fog_linear;

PARAM c[1] = { { 2 } };
TEMP R0;
TEMP R1;
TEX R0, fragment.texcoord[0], texture[0], 2D;
TEX R1, fragment.texcoord[1], texture[1], 2D;
MUL R0.xyz, R0, R1;
MUL R0.w, R0, fragment.color.primary;
MUL R0.xyz, R0, fragment.color.primary;
MUL R0.w, R1, R0;
MUL result.color.xyz, R0, c[0].x;
MUL result.color.w, R0, c[0].x;
END
```

# WMO Pixel Shaders

## MapObjDiffuse

### Direct3D 9

```
ps_3_0
def c0, 2, 0, 0, 0
dcl_color v0
dcl_texcoord v1.xy
dcl_fog v2.x
dcl_2d s0
texld r0, v1, s0
mul oC0.w, r0.w, v0.w
mul r0.xyz, r0, v0
mov r1.xyz, c2
mad r0.xyz, r0, c0.x, -r1
mad oC0.xyz, v2.x, r0, c2
```

# Liquid Pixel Shaders

## Buffer Format

* `c4`: `vec4(fogColor.rgb, unk)`

## psLiquidWater

### Direct3D 9

```
ps_3_0
def c0, 0.25, 0, 0, 0
dcl_color v0
dcl_color1 v1.xyz
dcl_texcoord v2.xy
dcl_texcoord1 v3.xy
dcl_fog v4.x
dcl_2d s0
dcl_2d s1
add r0.xyz, c0.x, v1
texld r1, v3, s1
mul r0.xyz, r0, r1.w
texld r2, v2, s0
mul r3.w, r2.w, v0.w
mad r3.xyz, v0, r2, r1
mov r0.w, c0.y
add r0, r0, r3
add r0.xyz, r0, -c4
mov oC0.w, r0.w
mad oC0.xyz, v4.x, r0, c4
```

## psLiquidMagma

### Direct3D 9

```
ps_3_0
def c0, 1, 0, 0, 0
dcl_color v0.xyz
dcl_texcoord v1.xy
dcl_fog v2.x
dcl_2d s0
texld r0, v1, s0
mad r0.xyz, v0, r0, -c4
mad oC0.xyz, v2.x, r0, c4
mov oC0.w, c0.x
```