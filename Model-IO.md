## Export

### Blender

These settings are based on Blender 4.0. Older versions may have slightly different configuration or less options.

<details>
  <summary>Click for visual example</summary>
  <img src="https://github.com/xivdev/Penumbra/assets/534235/97c0168c-69aa-44cf-9d76-5ab629a7e2da">
</details>

- **Bone Dir**<br/>"Temperance" provides best results. If your model is covered in large balls, you likely imported with "Blender" selected in this option.

## Authoring

### Attributes

## Import

### Blender

These settings are based on Blender 4.0. Older versions may have slightly different configuration or less options.

<details>
  <summary>Click for visual example</summary>
  <img src="https://github.com/xivdev/Penumbra/assets/534235/eb48a846-ccd9-476f-abd7-f5bdcfd31139">
</details>

- **Format**<br/>All options should work correctly, however "glTF Seperate" is recommended if providing files for debugging purposes.
- [x] **Include 🡒 Data 🡒 Custom Properties**<br/>Enable if using custom properties to [author attributes](#attributes).
- [x] **Mesh 🡒 Tangents**<br/>Typically should be enabled. While Penumbra _can_ calculate tangents, it's recommended that you leave that up to blender unless receiving errors.
- [ ] **Shape Keys 🡒 Optimize Shape Keys -> Use Sparse Accessor if better:**<br/>**Must** be disabled, or imports will likely fail.