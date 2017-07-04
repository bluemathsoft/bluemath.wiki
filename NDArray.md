NDArray is the central class of Bluemath library. It's used to input and output data to/from most of the APIs of this library.

Construction
===

You can create an NDArray 

* with shape and/or data type
```javascript
new NDArray({shape:[3,4,3],datatype:'i32'}); // 3-dimensional array with 32-bit integer storage
```

* initializing it with array data
```javascript
new NDArray([[1,1,1],[4,4,4]],{datatype:'f64'}); // 2x3 Matrix with 64-bit floating point (double) storage
```
* using standard functions
```javascript
zeros([2,2,2]); // Returns 2x2x2 NDArray of zeros
eye([4,4]); // Creates 4x4 Identity matrix
```

Indexing and Slicing
===

Operations
===
