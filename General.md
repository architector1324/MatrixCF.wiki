The **MatrixCF** framework is contained in the namespace *mcf*, which contains only one class `Mat<T>`. This class is a template wrapper over the `Array<T>` object of the **EasyCL** library (representing a flat array of data on host and device).
```c++
class mcf::Mat<T>{
    size_t h; // rows count
    size_t w; // columns count
    ecl::Array<T> array;
...
};
```

To create an object of this class:
```c++
mcf::Mat<T>();
mcf::Mat<T>(size_t h, size_t w);
mcf::Mat<T>(T* array, size_t h, size_t w);
```

Example:
```c++
mcf::Mat<float> A; // not-initialized matrix

// matrix with 3 rows and 4 columns (elements are not-initialized)
mcf::Mat<double> B(3, 4);

int ptr[] = {1, 2, 3, 4};
mcf::Mat<int> C(ptr, 2, 2);
/*
(1, 2)
(3, 4)
*/
```