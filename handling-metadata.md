image metadataa access
----------------------

```rust
use micro_png::*;

pub fn test_meta() {
    // 1. create simple image, actual content is not important here
    let data: Vec<Vec<RGBA>> = vec![
        vec![(255, 0, 0, 255), (0, 0, 0, 255)],
        vec![(0, 0, 0, 255), (255, 0, 0, 255)],
    ];

    // 2. write the image setting metadata
    build_apng(
         APNGBuilder::new("tmp/meta.png", ImageData::RGBA(vec![data]))
            .set_meta("Comment", "test comment") // normal text metadata
            .set_zmeta("Author", "test author")  // zlibbed text metadata
     ).expect("can't write tmp/meta.png");

     // 3. read it back
     let back = read_png("tmp/meta.png").unwrap();
     let meta = back.meta();

     // 4. verify saved metas
     assert_eq!(meta["Comment"], "test comment");
     assert_eq!(meta["Author"], "test author");
}
```