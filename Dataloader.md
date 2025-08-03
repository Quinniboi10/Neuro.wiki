## Image Data Loader
> ImageDataLoader(path, batch size, train test split, num threads, width, height)

*Loads images from a directory*


Expected directory structure
```
directory
├── type0
│   ├── img_1.jpg
│   └── img_2.jpg
├── type1
│   ├── img_1.jpg
│   └── img_2.jpg
...
```
```cpp
ImageDataLoader dataloader("../datasets/MNIST/", 128, 0.9, 12, 28, 28);
```