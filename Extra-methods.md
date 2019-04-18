Okay, in [previous](https://github.com/architector1324/MatrixCF/wiki/General) section we have seen how to create and control matrices. Let's do a little more stuff with this few methods:

1. Check matrices equality:
```c++
bool equals(const Mat<T>& X) const;
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);
mcf::Mat<int> B(p, 2, 2);
mcf::Mat<int> C(3, 2);

A.equals(B); // true
A.equals(C); // false

B[0][0] = 4;
A.equals(B); // false
```

2. Change matrix shape:
```c++
void reshape(size_t new_h, size_t new_w);
```

*Note*: `total_size` should be the same!

**Example**:
```c++
int p[] = {1, 2, 3, 4, 5, 6};
mcf::Mat<int> A(p, 3, 2);

std::cout << A << std::endl;

A.reshape(2, 3);
std::cout << A;

/*
(1, 2)
(3, 4)
(5, 6)

(1, 2, 3)
(4, 5, 6)
*/
```

3. Convert matrix to single row or column:
```c++
void ravel(mcf::RAVEL option = ROW);
```

*Note*:
```c++
mcf::RAVEL::ROW; // convert to row
mcf::RAVEL::COLUMN; // convert to column
```

**Example**:
```c++
int p[] = {1, 2, 3, 4};
mcf::Mat<int> A(p, 2, 2);

std::cout << A << std::endl;

A.ravel();
std::cout << A << std::endl;

A.ravel(mcf::RAVEL::COLUMN);
std::cout << A;

/*
(1, 2)
(3, 4)

(1, 2, 3, 4)

(1)
(2)
(3)
(4)
*/
```