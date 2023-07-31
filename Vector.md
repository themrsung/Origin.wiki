# Vector
[Vector](https://github.com/themrsung/Origin/blob/master/src/main/java/civitas/celestis/math/vector/Vector.java)
is a superinterface for all vectors, and contains the definition of vector-scalar arithmetic and basic utility methods.

    public interface Vector extends Serializable;

There is also a factory method `Vector#parse(String)` which can parse any vector-based type from a `String`.

All vectors and its derivative types are immutable, and require re-instantiation for modification.

# Vector2
[Vector2](https://github.com/themrsung/Origin/blob/master/src/main/java/civitas/celestis/math/vector/Vector2.java)
is a two-dimensional vector with components `x` and `y`.

    public class Vector2 implements Vector;

## Rotation
To rotate a 2D vector, simply specify an angle of rotation in radians.
Positive rotation translates to counter-clockwise rotation.

    final Vector2 v, r;
    r = v.rotate(Math.toRadians(45));

    // This assigns the resulting vector of rotating v 45 degrees counter-clockwise

# Vector3
[Vector3](https://github.com/themrsung/Origin/blob/master/src/main/java/civitas/celestis/math/vector/Vector3.java)
is a three-dimensional vector with components `x`, `y`, `z`.

    public class Vector3 implements Vector;

## Rotation
To rotate a 3D vector, either a `Rotation` or a `Quaternion` is required.
Both can be used to rotate a vector.

    final Vector3 a, b, c;

    final Rotation r;
    fianl Quaternion rq;
    
    final Vector3 b = a.rotate(r);
    final Vector3 c = a.rotate(rq);

# Vector4
[Vector4](https://github.com/themrsung/Origin/blob/master/src/main/java/civitas/celestis/math/vector/Vector4.java)
is a four-dimensional vector with components `w`, `x`, `y`, `z`.

    public class Vector4 implements Vector;

While 4D vectors have little use as a final type, they are the building blocks for the key classes
`Rotation` and `Quaternion`.

# Rotation
[Rotation](https://github.com/themrsung/Origin/blob/master/src/main/java/civitas/celestis/math/rotation/Rotation.java)
uses the axis/angle representation to denote the rotation of a 3D vector.

    public class Rotation extends Vector4;

Rotations follow the right-hand rule.

# Quaternion
[Quaternion](https://github.com/themrsung/Origin/blob/master/src/main/java/civitas/celestis/math/quaternion/Quaternion.java)
is a special 4D vector which can elegantly denote the rotation of a 3D vector.

    public class Quaternion extends Vector4;

While `Rotation` is more widely used as representations of rotation,
actual computation is always done in `Quaternion` by means of active conversion.
