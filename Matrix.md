# Matrix
A [Matrix](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/util/math/Matrix.java)
is a rectangular array of scalars, which can be used for any desired purpose.

Matrices internally store its values by using a two-dimensional fixed-size array of `double[][]`.
Thus the size of a matrix cannot be changed after instantiation.
Resizing requires re-instantiation, which can be achieved by `Matrix#resize(int, int)`.

## Instantiation
Matrices can be declared by either providing the dimensions, or a two-dimensional array of values to use.

    final Matrix m = new Matrix(2, 3); // Defines an empty matrix with 2 rows and 3 columns
    final Matrix n = new Matrix(2, 3, 3.14); // Defines a 2x3 matrix, then fills it with 3.14

    final Matrix o = new Matrix(new double[][] {{1, 2, 3}, {4, 5, 6}}); // Defines the values in one line

## Constraints
In order to ensure flawless arithmetic between matrices and vectors, the `@Numeric` constraint is enforced in the constructor.
If either `NaN` or an infinite value is provided, the constructor will throw an `IllegalArgumentException`.

## Accessing Values
Values of a matrix can be accessed and modified at any time.

    final Matrix m = new Matrix(10, 10, 100);
    final double d = m.get(2, 3); // Gets the value at row 2, column 3
    m.set(2, 3, 3.14) // Assigns 3.14 to row 2, column 3

Matrices can also be iterated.

    final Matrix m = new Matrix(3, 3, 100);
    m.forEach(System.out::println); // This will print '100.0' 9 times

    for (double v : m) {
        System.out.println(v); // Traditional for loops can be used as well
    }

## Arithmetic
Matrix-matrix arithmetic is supported natively by static methods in [Numbers](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/util/math/Numbers.java).

    final Matrix m = new Matrix(3, 3, 1);
    final Matrix n = new Matrix(3, 3, 2);
    
    final Matrix o = Numbers.add(m, n); // This will return a 3x3 matrix filled with 3

Matrix-vector arithmetic is currently in development.