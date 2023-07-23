# ArtemisObject
[Objects](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/object/ArtemisObject.java)
can be placed in levels, and interact with each other.

## Instantiation
Since `ArtemisObject` is an abstract interface, a discrete implementation is required for instaitation.
The abstract class `AbstractObject` is provided for easier instantiation.
There is also a non-abstract class `SimpleObject`, which can be useful for quick testing or debugging.

    // It is customary to use interfaces for type definitions
    final ArtemisObject object = SimpleObject.builder().build(); // This will initialize an object with no properties

All first-party objects provide a `Builder` class for easier implementation.
Builders can be accessed by their static getter method `ClassName#builder()`.

Here's an example of creating a rotating 100m sphere with a mass of 100kg.

    final ArtemisObject sphere = SimpleObject.builder()
        .rotationRate(Quaternion.fromAxisAngle(Vector.POSITIVE_Y, Math.toRadians(45)))
        .mass(100)
        .geometry(new SphereProfile(100))
        .build();

    // Builders allow easy instantiation in one line

You can also use a traditional all-args constructor. The list of arguments can be found in the source file.

## Moving an object

An object can be moved by either manually setting its location,
or changing its acceleration and letting the engine smoothly move the object over time.

    final ArtemisObject object; // This should be a real object

    // This forcefully moves the object 100m towards positive Z
    object.move(new Vector(0, 0, 100));

    // This adds 100m/s2 to the object's acceleration towards positive Z
    object.accelerate(new Vector(0, 0, 100));

There are also setter methods, if you want to ignore the existing location and acceleration.

    object.setLocation(new Vector(3, 1, 4));
    object.setAcceleration(Vector.ZERO); // This will stop the object

## Rotating an object

An object can be rotated by either setting its rotation, 
or changing the rate of rotation and letting the engine smoothly rotate the object over time.

    final Quaternion rotation = RotationBuilder.fromYawDegrees(45).build();

    // This forcefully rotates the object
    object.rotate(rotation);

    // This forcefully changes the rate of rotation
    object.setRotationRate(rotation);

You can also change the rotation of the object manually.

    // This sets the object's rotation
    object.setRotation(rotation);