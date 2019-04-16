In this section we will see how to work with *immutable* methods (they don't change current matrix) on cpu and gpu.

1. Apply function to each element of matrix:
```c++
void map(const std::function<T(const T&)>& f, Mat<T>& result, TRANSPOSE option = NONE) const;
void map(const std::string& f, Mat<T>& result, Computer& video, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

*Note*:
```c++
mcf::TRANSPOSE::NONE; // not transpose matrices
mcf::TRANSPOSE::FIRST; // transpose first matrix
mcf::TRANSPOSE::SECOND; // transpose second matrix (if > 1)
mcf::TRANSPOSE::BOTH;
```

Example:
```c++
float p[] = {1.0f, 2.0f, 3.0f, 4.0f};
mcf::Mat<float> A(2, 2);
mcf::Mat<float> B(2, 2);

A.map([](const T& v){
    return v / 2.0f;
}, B);

std::cout << A << std::endl;
std::cout << B;

/*
(1.0, 2.0)
(3.0, 4.0)

(0.5, 1.0)
(1.5, 2.0)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

float p[] = {1.0f, 2.0f, 3.0f, 4.0f};
mcf::Mat<float> A(2, 2);
mcf::Mat<float> B(2, 2);

video << A << B;
A.map("ret = v / 2.0f;", B, video);
video >> B;

std::cout << A << std::endl;
std::cout << B;

/*
(1.0, 2.0)
(3.0, 4.0)

(0.5, 1.0)
(1.5, 2.0)
*/
```