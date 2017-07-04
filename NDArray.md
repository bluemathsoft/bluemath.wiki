NDArray is the central class of Bluemath library. It's used to input and output data to/from most of the APIs of this library.

Construction
===

You can create an NDArray 

* With shape and/or data type
```javascript
// 3-dimensional array with 32-bit integer storage
new NDArray({shape:[3,4,3],datatype:'i32'}); 
```

* Initializing it with array data
```javascript
// 2x3 Matrix with 64-bit floating point (double) storage
new NDArray([[1,1,1],[4,4,4]],{datatype:'f64'}); 
```

* Using standard functions
```javascript
zeros([2,2,2]); // Returns 2x2x2 NDArray of zeros
eye([4,4]); // Creates 4x4 Identity matrix
```

Slicing
===
Bluemath supports extracting of NDArray slices using a syntax similar to numpy.
Slicing is supported by NDArray.slice function.

The function accepts number of arguments not greater than the dimensions of the NDArray.
Each argument could be a `number`, a `string` in format `<start>:<stop>` or `undefined` or `null`.

If the argument is a number then it represents a single slice, i.e. all the elements in the lower dimension 
are returned for this index in given dimension.
```javascript
let A = new NDArray([
  [2,4,6],
  [1,0,9],
  [0,2,3]
]);
A.slice(0); // [[2,4,6]]
```

If the argument is `undefined` or `null`, then that's interpreted as all items in the given dimension.
```javascript
A.slice(null); // [[2,4,6],[1,0,9],[0,2,3]]
A.slice(1,null); // [[1,0,9]]
```

A string argument of format `<start>:<stop>` is used to specify range of slices in the given dimension.
Both `<start>` and `<stop>` are optional.
```javascript

```

The argument order is interpreted as going from outermost dimension to innermost.

Caveats
---
* Negative indices not supported yet
* No support for `<start>:<stop>:<step>` format yet

Operations
===
