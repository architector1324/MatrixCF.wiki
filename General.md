The **MatrixCF** framework is contained in the namespace *mcf*, which contains only one class `Mat<T>`. This class is a template wrapper over the `array<T>` container of the **EasyCL** library (representing a flat array of data on host and device).
```c++
class mcf::Mat<T>{
    size_t h; // rows count
    size_t w; // columns count
    ecl::array<T> array;
...
};
```

### Constructors
Okay, what you can do? First you need to create some matrix!
```c++
mcf::Mat<T>();
mcf::Mat<T>(size_t h, size_t w);
mcf::Mat<T>(T* array, size_t h, size_t w);
```

**Example**:
```c++
mcf::Mat<float> A; // not-initialized matrix

// matrix with 3 rows and 4 columns (not-initialized elements)
mcf::Mat<double> B(3, 4);

int ptr[] = {1, 2, 3, 4};
mcf::Mat<int> C(ptr, 2, 2);
```

### Getters / setters
How about to know some info about our matrix?

1. Get `w`, `h` and `total_size`:
```c++
size_t getH() const;
size_t getW() const;
size_t getTotalSize() const; // count of elements in matrix
```

2. How about memory usage (in bytes)?:
```c++
size_t totalMemoryUsed() const;
```

3. Get references to array object:
```c++
array<T>& getArray();
const array<T>& getConstArray() const;
```

4. Control elements of matrix:
```c++
const T& getE(size_t, size_t) const;
void setE(const T&, size_t, size_t);
```

### Overloaded operators
You can use more convenient way to work with matrices - how about operators?

1. Get pointer to row or get element:
```c++
T* operator[](size_t);
```

**Example**:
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

**Example**:
```c++
void foo(int* a){
    a[0] = 5;
}

mcf::Mat<int> A(3, 3);
foo(A); // no problems
```

3. Out to stream:
```c++
std::ostream& << const Mat<T>&;
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);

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

**Example**:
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

**Example**:
```c++
int ptr[] = {1, 2, 3, 4, 5, 6};

mcf::Mat<int> A(ptr, 3, 2);
mcf::Mat<int> B(3, 2);
mcf::Mat<int> C = std::move(A); // grab all data from A to C (A uninitialized now)

B = std::move(C); // grab all data from C to B (C uninitialized now)
```

### Computer
**MatrixCF** framework provides you to work with matrices on gpu as well as on cpu! It's using `ecl::Computer` class to implement this. First of all, you need to know how to control data between host and device.

1. Send array to computer:
```c++
void send(ecl::Computer&, EXEC sync = SYNC);
```

2. Receive data from computer:
```c++
void receive(ecl::Computer&, EXEC sync = SYNC);
``` 

3. Release data on computer:
```c++
void release(ecl::Computer&, EXEC sync = SYNC);
```

4. Grab data from computer (receive and release):
```c++
void grab(ecl::Computer&, EXEC sync = SYNC);
```

Also you can use overloaded operators:
```c++
ecl::Computer& << Mat<T>&; // send
ecl::Computer& >> Mat<T>&; // receive
```

**Example**:
```c++
auto plat = ecl::System::getPlatform(0); // get first platform
auto video = ecl::Computer(0, plat, ecl::DEVICE::GPU); // get first gpu on platform

mcf::Mat<float> A(3, 3);

video << A; // send A to video
video >> A; // receive A from video

ecl::System::release();
```

### Serialization
You able to storage your matrices not only on RAM! Save and load matrix to json!
```c++
void save(const std::string&) const;
static Mat<T> load(const std::string&);
```

Format:
```c++
{
    "h": int,
    "w": int,
    "total_size": int,
    "array": [T]
}
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);

A.save("A.json");
auto B = mcf::Mat<int>::load("A.json");
```