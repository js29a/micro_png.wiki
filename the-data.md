data structure
--------------

`Image::data()` always returns RGBA as `(u16, u16, u16, u16)` vector of rows containing pixels, i.e. indexing looks this way:
```rust
let pixel = image.data()[y][x];
```
so it's a HDR image.

`Image::raw()` returns one of ImgeData enum variants:

| variant     | data         | meaning |
|-------------|--------------|---------|
| RGB(pixels) | vov (u8, u8, u8) | red, green, blue |
| RGBA(pixels)| vov (u8, u8, u8, u8) | red, green, blue, alpha |
| RGB16(pixels) | vov (u16, u16, u16) | red, green, blue |
| RGBA16(pixels)| vov (u16, u16, u16, u16) | red, green, blue, alpha |
| GRAY(pixels, depth) | vov u16, Grayscale | grayscale |
| GRAYA(pixels, depth) | vov (u16, u16), Grayscale | grayscale with alpha |
| NDX(pixels, palette, depth) | vov u8, vec of RGB, Palette | indexed (palette) image |
| NDXA(pixels, palette, depth) | vov u8, vec of RGBA, Palette | indexed (palette) image with alpha |

where vov is Vector of Vectors

Grayscale and Palette are enums