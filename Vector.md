# Vector
A [Vector](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/util/math/Vector.java)
is a three-dimensional representation of a direction and magnitude.

Vectors are an immutable type, and thus require re-instantiation to modify its values.

Vectors have three component scalars, which use the primitive type `double`.

## Instantiation

Vectors can be instantiated by assigning its three component scalars.

    final Vector v = new Vector(3, 1, 4);
    
    System.out.println(v.getX()); // This will print 3
    System.out.println(v.getY()); // This will print 1
    System.out.println(v.getZ()); // This will print 4

You can also start with one of the predefined constants and modify them.

    // Defines a rotation quaternion of 90 degrees on the Y axis
    final Quaternion rq = Quaternion.fromAxisAngle(POSITIVE_Y, Math.toRadians(90));
    final Vector p = Vector.POSITIVE_Z.rotate(rq);

    System.out.println(p); // This will print Vector{x=2.220446049250313E-16, y=0.0, z=1.0}

You may notice the minute error in the X value of the resulting vector.
This is an unfortunate side effect of using floating point numbers.

Arbitrary precision `BigDecimal` can be used to prevent this issue at the cost of performance,
which Artemis has not opted to do. The above margin of error is `0.0000000000000002220446049250313`,
which is more than acceptable even for semi-realistic simulators.

## Constraints
In order to execute physics tasks without failure, scalar components of vectors have the `@Numeric` annotation.
This prohibits the use of `NaN` and both positive and negative infinities.

Effectively infinite numbers can still be assigned using either `Double.MAX_VALUE` or `-Double.MAX_VALUE`.

## Arithmetic

Vectors support both vector-vector and vector-scalar arithmetic.
These methods can be accessed by a vector instance.

    final Vector v = new Vector(10, 0, 0);
    final Vector p = new Vector(0, 10, 10);
    final Vector q = v.add(p);

    System.out.println(q); // This will print Vector{x=10.0, y=10.0, z=10.0}

## Rotation

Vectors can be rotated by providing a rotation quaternion.
Rotation quaternions can be built using a [RotationBuilder](https://github.com/themrsung/Artemis/wiki/RotationBuilder)
if you are migrating from Euler angles. (yaw, pitch, roll)

    final Quaternion rq = Quaternion.fromAxisAngle(POSITIVE_Y, Math.toRadians(90));
    final Vector v = Vector.POSITIVE_Z.rotate(rq);

    System.out.println(p); // This will print Vector{x=2.220446049250313E-16, y=0.0, z=1.0}