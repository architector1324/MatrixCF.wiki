In this section we will see how to construct more complex matrices using *mutable* methods (methods that are changing our matrix) on cpu and gpu!

***Important note***: All OpenCL programs in matrices compute methods are compiling in runtime! So, to boost up the compute speed `ecl::Program` objects are caching in a static vector `cache`.

### Usage
```c++
mcf::Mat<T> A(h, w); // values are not-initialized
A.mutable_method(...);
```

### Methods
1. For each element:
```c++
void foreach(const std::function<void(size_t, size_t)>&);
void foreach(const std::string&, ecl::Computer&, ecl::EXEC sync = SYNC);
```

*Note*: You can use *C* syntax in computer foreach method. Builtin variables `i, j, h, w, result`

Example:
```c++
mcf::Mat<int> A(3, 3);

A.foreach([&A](size_t i, size_t j){
    A.setE(i + j, i, j);
});

std::cout << A;

/*
(0, 1, 2)
(1, 2, 3)
(2, 3, 4)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE:GPU);

mcf::Mat<int> A(3, 3);

video << A;
B.foreach("result[i * w + j] = i + j;", video);
video >> A;

std::cout << A;

/*
(0, 1, 2)
(1, 2, 3)
(2, 3, 4)
*/
```

2. Generate matrix from rule:
```c++
void gen(const std::function<T(size_t, size_t)>& f);
void gen(const std::string& f, Computer& video, EXEC sync = SYNC);
```

*Note*: You can use *C* syntax in computer gen method. Builtin variables are the same as in `foreach` method, but return value have to be stored in `ret` variable!

**Example**:
```c++
mcf::Mat<int> A(3, 3);

A.gen([](size_t i, size_t j){
    return i + j;
});

std::cout << A;

/*
(0, 1, 2)
(1, 2, 3)
(2, 3, 4)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE:GPU);

mcf::Mat<int> A(3, 3);

video << A;
B.gen("ret = i + j;", video);
video >> A;

std::cout << A;

/*
(0, 1, 2)
(1, 2, 3)
(2, 3, 4)
*/
```

3. Fill matrix with value:
```c++
void full(const T& value);
void full(const T& value, Computer& video, EXEC sync = SYNC);
```

**Example**:
```c++
mcf::Mat<int> A(3, 3);

A.full(2);
std::cout << A;

/*
(2, 2, 2)
(2, 2, 2)
(2, 2, 2)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE:GPU);

mcf::Mat<int> A(3, 3);

video << A;
A.full(2, video);
video >> A;

std::cout << A;

/*
(2, 2, 2)
(2, 2, 2)
(2, 2, 2)
*/
```

4. Fill matrix with zeros or ones:
```c++
void zeros();
void zeros(Computer& video, EXEC sync = SYNC);
```

```c++
void ones();
void ones(Computer& video, EXEC sync = SYNC);
```

5. Fill diagonal with value (other with zeros):
```c++
void eye(const T& value = T(1));
void eye(const T& value, Computer&, EXEC sync = SYNC);
```

**Example**:
```c++
mcf::Mat<int> A(3, 3);

A.eye(2);
std::cout << A;

/*
(2, 0, 0)
(0, 2, 0)
(0, 0, 2)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE:GPU);

mcf::Mat<int> A(3, 3);

video << A;
A.eye(2, video);
video >> A;

std::cout << A;

/*
(2, 0, 0)
(0, 2, 0)
(0, 0, 2)
*/
```

6. Copy values from another matrix:
```c++
void cpy(const Mat<T>& X);
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);
mcf::Mat<int> B(2, 2);

B.cpy(A);

std::cout << A << std::endl;
std::cout << B;

/*
(1, 2)
(3, 4)

(1, 2)
(3, 4)
*/
```

7. View matrix (share array pointer):
```c++
void view(Mat<T>& X);
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);
mcf::Mat<int> B(2, 2);

B.view(A);

A[0][0] = 5;

std::cout << A << std::endl;
std::cout << B;

/*
(5, 2)
(3, 4)

(5, 2)
(3, 4)
*/
```

8. Stack two matrices on current (horizontal):
```c++
void hstack(const Mat<T>& X, const Mat<T>& Y);
void hstack(const Mat<T>& X, const Mat<T>& Y, Computer& video, EXEC sync = SYNC);

void hstack(const std::vector<const Mat<T>*>& vec);
```

**Example**:
```c++
int a[] = {1, 2, 5, 6};
int b[] = {3, 4, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 4);

C.hstack(A, B);

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(5, 6)

(3, 4)
(7, 8)

(1, 2, 3, 4)
(5, 6, 7, 8)
*/
```

```c++
auto plat = ecl::System::getPlatform(0);
auto video = ecl::Computer(0, plat, ecl::DEVICE:GPU);

int a[] = {1, 2, 5, 6};
int b[] = {3, 4, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(2, 4);

video << A << B << C;
C.hstack(A, B);
video >> C;

std::cout << A << std::endl;
std::cout << B << std::endl;
std::cout << C;

/*
(1, 2)
(5, 6)

(3, 4)
(7, 8)

(1, 2, 3, 4)
(5, 6, 7, 8)
*/
```

9. Stack two matrices on current (vertical):
```c++
void vstack(const Mat<T>& X, const Mat<T>& Y);
void vstack(const Mat<T>& X, const Mat<T>& Y, Computer& video, EXEC sync = SYNC);

void vstack(const std::vector<const Mat<T>*>& vec);
```

**Example**:
```c++
int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(4, 2);

C.vstack(A, B);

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
auto video = ecl::Computer(0, plat, ecl::DEVICE:GPU);

int a[] = {1, 2, 3, 4};
int b[] = {5, 6, 7, 8};

mcf::Mat<int> A(a, 2, 2);
mcf::Mat<int> B(b, 2, 2);
mcf::Mat<int> C(4, 2);

video << A << B << C;
C.vstack(A, B);
video >> C;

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