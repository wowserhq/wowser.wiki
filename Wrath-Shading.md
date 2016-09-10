# Pixel Shaders

## MapObjOpaque

```arbfp1
!!ARBfp1.0
TEMP R0;
TEMP R1;
MOV R0.x, fragment.color.primary.w;
MUL R1.xyz, fragment.color.secondary, R0.x;
TEX R0.xyz, fragment.texcoord[0], texture[0], 2D;
MAD result.color.xyz, fragment.color.primary, R0, R1;
MOV result.color.w, fragment.color.primary;
END
```

Theory:

```
main() {
  vec4 sampled0 = texture(textures[0], coordinates[0]);

  vec4 result;

  result.rgb = vertexColor.rgb * sampled0.rgb + (light.rgb * vertexColor.a);
  result.a = vertexColor.a;
}
```