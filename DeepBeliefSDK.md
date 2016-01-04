# API Classes

* [Buffer](https://github.com/jetpacapp/DeepBeliefSDK/blob/42f95a766f297cbe16e1ea4dfd98d824d111220d/JavascriptLibrary/jpcnn.js#L73) - generalized array class. sometimes used at image level, sometimes batch level
  - stores TypedArray in `_data` (or `_quantizedData`)
  - shape stored in `Dimension` class in `_dims`
    - `[batch, rows, columns, channels]` (`this.valueAt(imageCount, y, x, channel)` from [showDebugImage](https://github.com/jetpacapp/DeepBeliefSDK/blob/42f95a766f297cbe16e1ea4dfd98d824d111220d/JavascriptLibrary/jpcnn.js#L196))
    - `[rows, columns, channels]` ( `this._dims.offset(originY, originX, 0);` from  [extractSubregion](https://github.com/jetpacapp/DeepBeliefSDK/blob/42f95a766f297cbe16e1ea4dfd98d824d111220d/JavascriptLibrary/jpcnn.js#L322))
* [Dimensions](https://github.com/jetpacapp/DeepBeliefSDK/blob/42f95a766f297cbe16e1ea4dfd98d824d111220d/JavascriptLibrary/jpcnn.js#L8) - shape class with some syntactic sugar
  - shape is a javascript Array stored in `_dims`


# GEMM
Javascript and WebGL versions use different matrix layouts

* javascript is column major
* webgl is row major

# LICENSE
[BSD 3-Clause](https://opensource.org/licenses/BSD-3-Clause)
