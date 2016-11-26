This page includes the most basic permute of every shader present in 3.3.5a.

# M2 Pixel Shaders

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