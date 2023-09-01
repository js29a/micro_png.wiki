serializing image using forced filter
-------------------------------------

When you're struggling for speed you can force using some filter instead of automatic filter selection.
To accomplish this task just call someting like `.set_filter(Filter::Paeth)` on 
[APNG builder](https://docs.rs/micro_png/0.3.4/micro_png/struct.APNGBuilder.html).

```rust
use micro_png::*;

fn faster() {
    // 1. create simple image, actual content is not important here
    let data: Vec<Vec<RGBA>> = vec![
        vec![(255, 0, 0, 255), (0, 0, 0, 255)],
        vec![(0, 0, 0, 255), (255, 0, 0, 255)],
        vec![(0, 255, 0, 255), (255, 255, 0, 255)],
    ];

    // 2. serialize the image
    build_apng(
         APNGBuilder::new("tmp/paeth.png", ImageData::RGBA(vec![data]))
         .set_filter(Filter::Paeth) // HERE: force Paeth filter
     ).expect("can't write into u8");
}
```