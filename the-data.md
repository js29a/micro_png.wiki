data structure
--------------

Image::data() always returns RGBA as (u16, u16, u16, u16) vector of rows containing pixels, i.e. indexing looks this way:
```rust
let pixel = image.data()[y][x];
```

Image::raw() returns one of ImgeData enum variants:
- `RGB(data)` - (u8, u8, u8)

| variant     | data         | meaning |
|-------------|--------------|---------|
| RGB(pixels) | (u8, u8, u8) | red, green, blue |
| RGBA(pixels)| (u8, u8, u8, u8) | red, green, blue, alpha |
| RGB16(pixels) | (u16, u16, u16) | red, green, blue |
| RGBA16(pixels)| (u16, u16, u16, u16) | red, green, blue, alpha |
