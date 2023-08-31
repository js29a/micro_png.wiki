copy RGBA 8-bit image into same format and into HDR format
----------------------------------------------------------

```rust
use micro_png::*;

fn image_copy() {
    // 1. load the file, expecting RGBA 8 bit
    let image = read_png("fixtures/test.png").expect("can't load test.png");

    // 2. save it as TrueColor RGBA
    if let ImageData::RGBA(rgba) = image.raw() { // be paranoid
        build_apng(APNGBuilder::new("tmp/test-copy.png", ImageData::RGBA(rgba.to_vec()))).unwrap()
    }
    else {
        panic!("sth wrong with fixtures/test.png")
    }

    // 3. save it as HDR (16 bit component depth)
    build_apng(APNGBuilder::new("tmp/test-HDR.png", ImageData::RGBA16(vec![image.data()]))).unwrap();
}

```