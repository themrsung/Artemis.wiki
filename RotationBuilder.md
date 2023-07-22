# RotationBuilder
[RotationBuilder](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/util/math/RotationBuilder.java)
is a builder class for rotation quaternions.
While efficient and precise, rotation quaternions can be intimidating to use for first-time users.
Thus, a builder class for converting either Euler angles or axis/angle representation is provided in Artemis.

## Definition of Euler Angles
Since there is no universal definition of Euler angles, unfortunately the definition of Euler angles in Artemis is arbitrary as well.
The definition can also be found in the JavaDoc comments of `RotationBuilder`.

**Yaw** is defined as rotation along the Y axis. 
Yaw is zero when facing directly forward(towards positive Z), and increments counter-clockwise.

**Pitch** is defined as rotation along the Z axis.
Pitch is zero when facing directly forward(towards positive Z), and increments upwards.

**Roll** is defined as rotation along the X axis.
Roll is zero when being perfectly upright(towards positive X), and increments downwards.

All definitions follow the right-hand-rule of its axes' corresponding positive unit vector.
## Building a Rotation Quaternion

First, you need to obtain an instance of `RotationBuilder`.
This can be achieved by either a constructor call, or a static initializer.

    // Initializes a builder class with no rotation
    final RotationBuilder builder = new RotationBuilder();

    // Initializes a builder class with 23 degrees of yaw
    final RotationBuilder builderFromYaw = RotationBuilder().fromYawDegrees(23);

Then, you can add or subtract both Euler angles and axis/angle notation as many times as you wish.

    builder.addYawDegrees(34);
    builder.addPitchDegrees(-220);
    builder.addRadians(new Vector(3.3, 2.1, 2.9), 23);

When you are done, simply call `RotationBuilder#build()` to get your rotation quaternion.

    final Quaternion rq = builder.build();

This is all intended to be done in one line.

    final ArtemisObject object; // In reality, this would be a real object

    object.rotate(RotationBuilder.fromPitchDegrees(34).addYawDegrees(23).build()); // All done in one line

## Converting back to Euler Angles

Due to the ambiguity of the definition of Euler angles, Artemis has opted to drop support for native rotation quaternion to Euler angle conversion.
The method to convert rotation quaternions to Euler angles can be easily found online,
and you can implement your own class or static method of doing this if you feel it is necesssary.
