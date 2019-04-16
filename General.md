The **MatrixCF** framework is contained in the namespace *mcf*, which contains only one class `Mat<T>`. This class is a template wrapper over the `Array<T>` object of the **EasyCL** library (representing a flat array of data on host and device).
```c++
class mcf::Mat<T>{
    size_t h; // rows count
    size_t w; // columns count
    ecl::Array<T> array;
...
};
```

### Constructors
Okay, what you can do? First you need to create matrix!
1. Not-initialized matrix:
```c++
mcf::Mat<T>();
```

Example:
```c++
mcf::Mat<float> A; // not-initialized matrix
```

2. Matrix with not-initialized elements:
```c++
mcf::Mat<T>(size_t h, size_t w);
```

Example:
```c++
// matrix with 3 rows and 4 columns
mcf::Mat<double> B(3, 4);
```

3. Matrix from pointer:
```c++
mcf::Mat<T>(T* array, size_t h, size_t w);
```

Example:
```c++
int ptr[] = {1, 2, 3, 4};
mcf::Mat<int> C(ptr, 2, 2);
/*
(1, 2)
(3, 4)
*/
```

### Getters / setters
How about to know some info about our matrix?

1. Get `w`, `h` and `total_size`:
```c++
const size_t getH() const;
const size_t getW() const;
const size_t getTotalSize() const; // count of elements in matrix
```

2. How about memory usage (in bytes)?:
```c++
size_t totalMemoryUsed() const;
```

3. Get references to array object:
```c++
Array<T>& getArray();
const Array<T>& getConstArray() const;
```

4. Control elements of matrix:
```c++
const T& getE(size_t, size_t) const;
void setE(const T&, size_t, size_t);
```

### Overloaded operators
You can use more convinient way to work with matrices - how about operators?

1. Get pointer to row or get element:
```c++
T* operator[](size_t);
```

Example:
```c++
int ptr[] = {1, 2, 3, 4};
mcf::Mat<int> A(ptr, 2, 2);

A[0]; // address of first row
A[1]; // address of second row

A[0][0] = 5; // ok
A[1][0] = A[0][0]; // ok!
```

2. Cast to pointer (to array):
```c++
operator T*();
operator const T*() const;
```

Example:
```c++
void foo(int* a){
    a[0] = 5;
}

mcf::Mat<T> A(3, 3);
foo(A); // no problems
```

3. Out to stream:
```c++
std::ostream& << const Mat<T>&;
```

Example:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<T> A(p, 2, 2);

std::cout << A;
/*
(1, 2)
(3, 4)
*/
```

### Copy / move
Okay, what next? You can use copy / move constructors or operators!
1. Copy
```c++
Mat<T> A(const Mat<T>&);
A = const Mat<T>&;
```

Example:
```c++
int ptr[] = {1, 2, 3, 4, 5, 6};

mcf::Mat<int> A(ptr, 3, 2);
mcf::Mat<int> B(3, 2);
mcf::Mat<int> C = A; // copy constructor

B = A; // clear B and copy all data from A
```

2. Move
```c++
Mat<T>A(Mat<T>&&);
A = std::move(Mat<T>&&);
```

Example (move):
```c++
int ptr[] = {1, 2, 3, 4, 5, 6};

mcf::Mat<int> A(ptr, 3, 2);
mcf::Mat<int> B(3, 2);
mcf::Mat<int> C = std::move(A); // grab all data from A to C (A uninitialized now)

B = std::move(C); // grab all data from C to B (C uninitialized now)
```