# Pipeline
Pipeline functionality helps improve performance by reducing memory transfers to and from the GPU.

## Tensor
Since pipeline mode allows reuse of existing data (without transferring out of GPU memory) a little explicit memory management is required. The `Tensor` object helps keep this simple. It's a lightweight wrapper around data stored in GPU memory.

### constructor
```javascript

/* create a data tensor (2-D only, right now) for use in pipeline functions 
   this allocates, and optionally fills, memory on the GPU with data.

    shape - shape of tensor [M, N]
              M  - number of rows
              N  - number of columns
    data - Float32Array of length M * N, containing initial data
           if `null` memory will be allocated but left empty.

 */
var shape = [M, N];
var t0 = weblas.pipeline.Tensor(shape, data);
```

### delete
```javascript
/* delete a Tensor from GPU memory, when you're done with it.
 */
t0.delete();
```

### transfer
```javascript
/* transfer the data from GPU memory, making it available to Javascript
   code in a Float32Array.

    keep - whether or not to keep the data for the existing Tensor in GPU memory.
           by default the existing memory is freed and the Tensor can no longer
           be used. set this to true if you want to use this Tensor in later
           calculations, but need to inspect it's data now.

 */
var result = t0.tranfer(keep);

var firstElement = result[0];
```

### transpose
```javascript
/*  tranpose an existing Tensor and return the tranpose as a new Tensor, 
    optionally preserving the old one.

    keep - whether or not to keep the existing Tensor (by default
           the existing tensor is deleted).

 */
var t0T = t0.tranpose(keep);
```

### reshape
```javascript
/* reshape an existing Tensor and return it as a new Tensor,
   optionally preserving the old one.

    shape - the new shape for the tensor. must have the same total 
            element count (that is, M2*N2 must be equal to M*N)
    keep  - whether or not to keep the existing Tensor (by default
            the existing tensor is deleted).

 */
var shape = [M2, N2]
var t1 = t0T.reshape(shape, keep);
```

## Operations
Since the `Tensor` object stores information about shape, when accessing operations in pipeline mode the shape related arguments are no longer required.

```javascript
var t1 = weblas.pipeline.sscal(a, b, t0);
```

```javascript
// in pipeline mode the second slot (t1 here) must be transposed
var t3 = weblas.pipeline.sgemm(alpha, t0, t1, beta, t2);
```

When you're done with intermediate results call `Tensor.delete`.
```javascript
t0.delete();
```
If you call `transfer` on a `Tensor`, you don't have to delete it.
```javascript
// no need to delete this one. transfer does that for you.
var result = t3.transfer();
```

Typically there will be a few Tensor objects that stay in memory long-term (that's why you're using pipeline mode, after all). Closing a browser tab or moving to a new page will usually delete these (when the WebGL context get's deleted). However, if you're doing a lot of dynamic stuff on a single page, you may need to manually call `delete` on these `Tensor` objects as well, when you're done with them.