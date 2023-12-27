Interfaces: <https://go.dev/tour/methods/9>

An interface type is defined as a set of method signatures, such as `Abs() float64`. A value of interface type can hold **any value that implements these method**.

## Interfaces are implemented implicitly

A type implements an interface by implementing its methods. There is no explicit declaration.

## Interface values

Under the hood, interface values can be thought of as a tuple of a value and a concrete type: `(value, type)`.

An interface value holds a value of a specific underlying concrete type. Calling a method on an interface value executes the method of the same name on its underlying type.