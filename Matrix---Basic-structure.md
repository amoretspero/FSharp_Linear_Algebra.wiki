This section describes how matrix class is implemented.  
  
## Matrix  
By Wikipedia, matrix is defined as follows:  
*In mathematics, a matrix (plural matrices) is a rectangular array of numbers, symbols, or expressions, arranged in rows and columns.*  
  
## Internal structure of matrix  
In FSharp_Linear_Algebra, elements of matrix is implemented with <code>Array2D</code> object. This is denoted as <code>'T [,]</code> in the real code and you can see it with intellisense of Visual Studio 2015 or Visual Studio Code. Of course, for sparse arrays, it wastes too much space when matrix goes larger, but I left it with default <code>Array2D</code> implementation since that kind of optimization will be supported at very far future.  
Matrix element of <code>Array2D</code> object is row-major and you can access n-th row as <code>[n, \*]</code> of element, and m-th column as <code>[\*, m]</code>.  
Computational cost of element get, set is both O(1), which is benefit from choosing <code>Array2D</code> object for internal structure.  
  
## Structure of matrix object.  
FSharp_Linear_Algebra's matrix object has three instance properties, <code>mat.rowCnt</code>, <code>mat.columnCnt</code> and <code>mat.element</code>. <code>rowCnt</code> property gets given matrix's number of rows, and <code>columnCnt</code> gets number of columns. <code>element</code> gets element of matrix as <code>Array2D</code> object, and you can freely get or set each element of matrix.