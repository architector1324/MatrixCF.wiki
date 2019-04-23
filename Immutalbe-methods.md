In this section we will see how to work with *immutable* methods (they don't change current matrix) on cpu and gpu.

### Usage
```c++
// A values have to be already initialized

mcf::Mat<T> B(h, w); // values are not-initialized
A.immutable(B, ...);
```

### Methods
1. Apply function to each element of matrix:
```c++
void map(const std::function<T(const T&)>& f, Mat<T>& result, TRANSPOSE option = NONE) const;
void map(const std::string& f, Mat<T>& result, Computer& video, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

*Note*: You can use *C* syntax on computer map function. Builtin variables: `v, ret`. Return value have to be stored in `ret` variable!

*Note*:
```c++
mcf::TRANSPOSE::NONE; // not transpose matrices
mcf::TRANSPOSE::FIRST; // transpose first matrix
mcf::TRANSPOSE::SECOND; // transpose second matrix (if > 1)
mcf::TRANSPOSE::BOTH;
```

**Example**:
```c++
float p[] = {1.0f, 2.0f, 3.0f, 4.0f};
mcf::Mat<float> A(p, 2, 2);
mcf::Mat<float> B(2, 2);

A.map([](const float& v){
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
mcf::Mat<float> A(p, 2, 2);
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

2. Apply 2d-function to each elements of two matrices:
```c++
void transform(const Mat<T>& X, const std::function<T(const T&, const T&)>& f, Mat<T>& result, TRANSPOSE option = NONE) const;
void transform(const Mat<T>& X, const std::string& f, Mat<T>& result, Computer& video, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

*Note*: You can use *C* syntax on computer transform function. Builtin variables: `v1, v2, ret`. Return value have to be stored in `ret` variable!

**Example**:
```c++
int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

A.transform(B, [](const int& v1, const int& v2){
    return v1 + v2;
}, C);

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(6, 8)
(10, 12)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

video << A << B << C;
A.transform(B, "ret = v1 + v2;", C, video);
video >> C;

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(6, 8)
(10, 12)
*/
```

3. Tranpose matrix:
```c++
void transpose(Mat<T>&) const;
void transpose(Mat<T>&, Computer&, EXEC sync = SYNC) const;
```

**Example**:
```c++
int p[] = {1, 2, 3, 4, 5, 6};
mcf::Mat<int> A(p, 3, 2);
mcf::Mat<int> B(3, 2);

A.transpose(B);

std::cout << A << std::endl;
std::cout << B;

/*
(1, 2)
(3, 4)
(5, 6)

(1, 3, 5)
(2, 4, 6)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int p[] = {1, 2, 3, 4, 5, 6};
mcf::Mat<int> A(p, 3, 2);
mcf::Mat<int> B(3, 2);

video << A << B;
A.transpose(B, video);
video >> B;

std::cout << A << std::endl;
std::cout << B;

/*
(1, 2)
(3, 4)
(5, 6)

(1, 3, 5)
(2, 4, 6)
*/
```

4. Reduce matrix (to scalar):
```c+
T reduce() const;
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);

std::cout << A.reduce(); // 1 + 2 + 3 + 4 = 10
```

5. Reduce matrix:
```c++
void reduce(Mat<T>& result, REDUCE option = FULL, TRANSPOSE transpose_option = NONE) const;
void reduce(Mat<T>& result, Computer&, REDUCE option = FULL, TRANSPOSE transpose_option = NONE, EXEC sync = SYNC) const;
```

*Note*:
```c++
mcf::REDUCE::FULL; // full reduce
mcf::REDUCE::ROWS; // reduce rows
mcf::REDUCE::COLUMNS; // reduce columns
```

**Example**:
```c++
int p[] = {1, 2, 3, 4, 5, 6};
mcf::Mat<int> A(p, 3, 2);
mcf::Mat<int> B(3, 1);

A.reduce(B, mcf::REDUCE::COLUMNS);

std::cout << A << std::endl;
std::cout << B;

/*
(1, 2)
(3, 4)
(5, 6)

(3)
(7)
(11)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int p[] = {1, 2, 3, 4, 5, 6};
mcf::Mat<int> A(p, 3, 2);
mcf::Mat<int> B(3, 1);

video << A << B;
A.reduce(B, video, mcf::REDUCE::COLUMNS);
video >> B;

std::cout << A << std::endl;
std::cout << B;

/*
(1, 2)
(3, 4)
(5, 6)

(3)
(7)
(11)
*/
```

6. Add two matrices:
```c++
void add(const Mat<T>& X, Mat<T>& result, TRANSPOSE option = NONE) const;
void add(const Mat<T>& X, Mat<T>& result, Computer& video, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

**Example**:
```c++
int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

A.add(B, C);

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(6, 8)
(10, 12)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

video << A << B << C;
A.add(B, C, video);
video >> C;

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(6, 8)
(10, 12)
*/
```

7. Subtract two matrices:
```c++
void sub(const Mat<T>& X, Mat<T>& result, TRANSPOSE option = NONE) const;
void sub(const Mat<T>& X, Mat<T>& result, Computer& video, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

8. [Hadamard product](https://en.wikipedia.org/wiki/Hadamard_product_(matrices)):
```c++
void hadamard(const Mat<T>& X, Mat<T>& result, TRANSPOSE option = NONE) const;
void hadamard(const Mat<T>& X, Mat<T>& result, Computer& video, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

**Example**:
```c++
int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

A.hadamard(B, C);

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(5, 12)
(21, 32)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

video << A << B << C;
A.hadamard(B, C, video);
video >> C;

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(5, 12)
(21, 32)
*/
```

9. Multiply by scalar:
```c++
void mul(const T&, Mat<T>&, TRANSPOSE option = NONE) const;
void mul(const T&, Mat<T>&, Computer&, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);
mcf::Mat<int> B(2, 2);

A.mul(2, B);

std::cout << A << std::endl;
std::cout << B;

/*
(1, 2)
(3, 4)

(2, 4)
(6, 8)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);
mcf::Mat<int> B(2, 2);

video << A << B;
A.mul(2, B, video);
video >> B;

std::cout << A << std::endl;
std::cout << B;

/*
(1, 2)
(3, 4)

(2, 4)
(6, 8)
*/
```

10. Matrix multiplication:
```c++
void mul(const Mat<T>& X, Mat<T>& result, TRANSPOSE option = NONE) const;
void mul(const Mat<T>& X, Mat<T>& result, Computer& video, TRANSPOSE option = NONE, EXEC sync = SYNC) const;
```

**Example**:
```c++
int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

A.mul(B, C);

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(19, 22)
(43, 50)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 2);

video << A << B << C;
A.mul(B, C, video);
video >> C;

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)

(5, 6)
(7, 8)

(19, 22)
(43, 50)
*/
```

11. Split matrices from current (horizontal):
```c++
void hsplit(Mat<T>& X, Mat<T>& Y) const;
void hsplit(Mat<T>& X, Mat<T>& Y, Computer& video, EXEC sync = SYNC) const;
```

**Example**:
```c++
int p[] = {1, 2, 3, 4, 5, 6, 7, 8};
mcf::Mat<int> A(p, 2, 4);
mcf::Mat<int> B(2, 2);
mcf::Mat<int> C(2, 2);

A.hsplit(B, C);

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2, 3, 4)
(5, 6, 7, 8)

(1, 2)
(5, 6)

(3, 4)
(7, 8)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int p[] = {1, 2, 3, 4, 5, 6, 7, 8};
mcf::Mat<int> A(p, 2, 4);
mcf::Mat<int> B(2, 2);
mcf::Mat<int> C(2, 2);

video << A << B << C;
A.hsplit(B, C, video);
video >> B >> C;

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2, 3, 4)
(5, 6, 7, 8)

(1, 2)
(5, 6)

(3, 4)
(7, 8)
*/
```

12. Split matrices from current (vertical):
```c++
void vsplit(Mat<T>& X, Mat<T>& Y) const;
void vsplit(Mat<T>& X, Mat<T>& Y, Computer& video, EXEC sync = SYNC) const;
```

**Example**:
```c++
int p[] = {1, 2, 3, 4, 5, 6, 7, 8};
mcf::Mat<int> A(p, 4, 2);
mcf::Mat<int> B(2, 2);
mcf::Mat<int> C(2, 2);

A.vsplit(B, C);

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)
(5, 6)
(7, 8)

(1, 2)
(3, 4)

(5, 6)
(7, 8)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU);

int p[] = {1, 2, 3, 4, 5, 6, 7, 8};
mcf::Mat<int> A(p, 4, 2);
mcf::Mat<int> B(2, 2);
mcf::Mat<int> C(2, 2);

video << A << B << C;
A.vsplit(B, C, video);
video >> B >> C;

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(3, 4)
(5, 6)
(7, 8)

(1, 2)
(3, 4)

(5, 6)
(7, 8)
*/
```