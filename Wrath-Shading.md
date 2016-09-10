# Pixel Shaders

## MapObjOpaque

### Permutation 0

```arbfp1
!!ARBfp1.0

OPTION ARB_fog_linear;

PARAM c[1] = {
  { 2 }
};

TEMP R0;

TEX R0.xyz, fragment.texcoord[0], texture[0], 2D;
MUL R0.xyz, fragment.color.primary, R0;
MUL result.color.xyz, R0, c[0].x;
MOV result.color.w, fragment.color.primary;

END
```

### Permutation ?

```arbfp1
!!ARBfp1.0

OPTION ARB_fog_linear;

PARAM c[3] = {
  { 2 },
  program.local[1..2]
};

TEMP R0;

TEX R0.xyz, fragment.texcoord[0], texture[0], 2D;
SLT R0.w, fragment.color.primary, c[2];
MUL R0.xyz, fragment.color.primary, R0;
KIL -R0.w;
MUL result.color.xyz, R0, c[0].x;
MOV result.color.w, fragment.color.primary;

END
```