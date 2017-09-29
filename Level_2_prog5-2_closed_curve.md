## Inheritance and Polymorphism

#### Programming Assignment 5-2

1. Use the code in [ClosedCurve-5.2.zip](../../blob/master/W1D5-polymorphism/ClosedCurve-5.2.zip "Sample Code") as a starting point.

    Add a new class `Rectangle` having instance variables `width` and
    `length` of type `double`. `Rectangle` should inherit from `ClosedCurve`.
    Implement the `computeArea` method, as appropriate. Modify
    the `Test` class so that the area of `Rectangle` instance is also computed.

    Use the version of the `Triangle` class that accepts in its
    constructor three sides instead of a base and height.
    (The code provided for this exercise has an implementation of this kind.)

    For your test, use these dimensions for your closed curves:

    ```
    triangle: sides 4, 5, 6
    square: side 3
    rectangle: width 3, length 7
    circle: radius 3
    ```

    Output should look like this:

    ```bash
    The area of this Triangle is 9.921567416492215
    The area of this Square is 9.0
    The area of this Rectangle is 21.0
    The area of this Circle is 28.274333882308138
    ```

2. Format the output to have only two decimal places.

