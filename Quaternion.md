# Quaternion
[Quaternions](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/util/math/Quaternion.java)
are used to calculate the rotation of vectors.

Quaternions are an immutable type, and require re-instantiation to modify its values.

Quaternions have four scalar components, which use the primitive type `double`.
The scalar part of the quaternion is labeled `w`, and the vector part components are labeled `x`, `y`, `z`.

## Rotation quaternion
Rotation quaternions are a subset of quaternions with a magnitude of 1.
These are the quaternions used to rotate vectors.

## Instantitation

Quaternions can either be declared by its four component scalars, or by providing a scalar and a vector.

    // Defining an identity quaternion
    final Quaternion q = new Quaternion(1, 0, 0, 0);
    final Quaternion p = new Quaternion(1, Vector.ZERO);

Rotation quaternions can be easily declared by using the static method `Quaternion#fromAxisAngle(Vector, double)`.

    // Defines a 45 degree counter-clockwise turn around the Y axis
    final Quaternion r = Quaternion.fromAxisAngle(Vector.POSITIVE_Y, Math.toRadians(45));

## Constraints
In order to execute physics tasks without failure, scalar components of quaternions have the `@Numeric` annotation.
This prohibits the use of `NaN` and both positive and negative infinities.

Effectively infinite numbers can still be assigned using either `Double.MAX_VALUE` or `-Double.MAX_VALUE`.

## Arithmetic
Quaternions support both quaternion-quaternion and quaternion-scalar arithmetic.

    final Quaternion q = new Quaternion(1, 0, 0, 0);
    final Quaternion p = new Quaternion(0, 1, 1, 1);
    final Quaternion r = q.add(p);

    System.out.println(r); // This will print Quaternion{w=1.0, x=1.0, y=1.0, z=1.0}

## Rotation
In the case of rotation quaternions, they can be rotated similarly to vectors.
Rotation is achieved by performing right-multiplication.
Note that quaternion multiplication is non-commutative. (their order matters)

    final Quaternion q = Quaternion.IDENTITY_QUATERNION; // (1, 0, 0, 0) is defined as a constant
    final Quaternion p = Quaternion.fromAxisAngle(Vector.POSITIVE_Y, Math.toRadians(45));

    // This will rotate q by p (multiply the right quaternion by the left)
    final Quaternion r = p.multiply(q); // The order is important

Rotation of objects is automatically handled in `ArtemisObject#rotate`,
and most developers won't have to worry about rotating individual quaternions.

## Scaling a Rotation Quaternion
Scaling rotation quaternions is not as simple as performing quaternion-scalar multiplication
since that would change the magnitude of the quaternion, making it no longer a rotation quaternion.
There is a dedicated `Quaternion#scale(double)` method for scaling rotation quaternions.

For those who are interested in how the method works, here's the explanation.

Firstly, the rotation quaternion is converted to axis/angle notation by splitting the scalar and vector parts.
Then, only the angle is scaled by the given scalar.
Finally, the scaled angle and axis is converted back to a rotation quaternion.

This is just the concept of how it works, and the actual implementation is a simplified equation of doing this efficiently.