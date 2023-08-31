data structure
--------------

`Image::data()` always returns RGBA as `(u16, u16, u16, u16)` vector of rows containing pixels, i.e. indexing looks this way:
```rust
let pixel = image.data()[y][x];
```
so it's a HDR image.

`Image::raw()` returns one of ImageData enum variants:

| variant     | data         | components |
|-------------|--------------|---------|
| RGB(pixels) | vovov (u8, u8, u8) | red, green, blue - TrueColor |
| RGBA(pixels)| vovov (u8, u8, u8, u8) | red, green, blue, alpha - TrueColor |
| RGB16(pixels) | vovov (u16, u16, u16) | red, green, blue - HDR |
| RGBA16(pixels)| vovov (u16, u16, u16, u16) | red, green, blue, alpha - HDR |
| GRAY(pixels, depth) | vovov u16, Grayscale | grayscale - 1, 2, 4, 8 or 16 bits |
| GRAYA(pixels, depth) | vovov (u16, u16), Grayscale | grayscale with alpha - 8 or 16 bits |
| NDX(pixels, palette, depth) | vovov u8, vec of RGB, Palette | indexed (palette) image - 1, 2, 4 or 8 bits |
| NDXA(pixels, palette, depth) | vovov u8, vec of RGBA, Palette | indexed (palette) image with alpha - 1, 2, 4 or 8 bits |

where vov is Vector of Vectors of Vectors - frames then rows then pixels

Grayscale and Palette are enums