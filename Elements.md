<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Elements
Elements are primitive types that do not contain any subcomponents. Each element has an immutable
value. And although the value of an element cannot be changed, many elements provide functions that
operate on one or more elements to produce a new element.

The following UML class diagram shows a high-level view of the elemental component types.

![Elements](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Elements.jpg)

Abstract type names are _italicized_ whereas concrete type names are not.

### Element Types

##### Angle
An angle element represents an angular measurement in the range `(-π..π]` and supports the
trigonometric operations associated with geometry and complex analysis. Some example angles:
 * `~π`
 * `~-1.601`
 * `~90($units: $degrees)`
 * `~τ` tau is the same as `~2π` or `~0`

##### Time Duration
A duration element represents a "duration of time" represented in
[ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. A time duration may be the difference
between two moments in time, and a duration may be added to or subtracted from a moment in time
to give a new moment in time. Duration elements are also scalable. Some example time durations:
 * `~PT27M45S` is 27 minutes and 45 seconds
 * `~P5W` is 5 weeks
 * `~P3M2DT15H31M` is 3 months, 2 days, 15 hours and 31 minutes
 * `~P6Y5M4DT3H2M1S` is 6 years, 5 months, 4 days, 3 hours, 2 minutes and 1 second
 * `~P0D` is a zero duration of time

##### Moment in Time
A moment element represents a "moment in time" using [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)
format and may be parameterized with the location of where the moment in time occurred. Some
example moments in time (and space):
 * `<1962-04-01>` is April Fool's Day 1962
 * `<2018-08-24T17:30>` is 5:30pm on August 24th, 2018
 * `<2017-12-30T13:38:35.726>($country: "Spain", $city: "Madrid")`

##### Complex Number
A number element supports many types of numbers including integers, real and imaginary
numbers, and even complex numbers. A complex number can be in rectangular form or polar form in
which case the imaginary part of the complex number is an angle. Complex elements support scaling
and numerical operations. Some example complex numbers:
 * `42`
 * `e` Euler's constant
 * `φ` the golden mean
 * `1.23E-56`
 * `-5i`
 * `(-3, 4i)` in rectangular form
 * `(1 e^~π i)` in polar form
 * `∞` infinity

##### Regular Expression Pattern
A pattern element captures a [_regular expression_](https://en.wikipedia.org/wiki/Regular_expression)
string pattern or a composite component template pattern that can be used to match other components.
Some example patterns:
 * `none` matches nothing
 * `any` matches anything
 * `"foo[bB]ar"?` matches `"foobar"` and `"fooBar"`

##### Percent
A percent element represents a percentage of something. Percent elements support scaling operations.
Some example percents:
 * `0%`
 * `-25%`
 * `152.7%`

##### Probability
A probability element supports both the traditional boolean values of `false` and `true`, as well
as all fractions in the range `(0..1)`. This allows the Bali Document Notation™ to support
[fuzzy logic](https://en.wikipedia.org/wiki/Fuzzy_logic) operations. Probability elements also
support all logic functions. Some example probabilities:
 * `false` same as zero
 * `.5` even odds
 * `true` same as one

Notice that probabilities do not include the leading zero in front of the decimal place.

##### Resource
A resource element represents any _universal resource identifier_ including email addresses,
web addresses, and Bali documents stored in the Bali Nebula™. Some example resources:
 * `<https://google.com/>`
 * `<mailto:craterdog@gmail.com>`

##### Unique Tag
A tag element defines a potentially [_galactically unique_](https://docs.google.com/viewer?url=https://github.com/craterdog-bali/js-bali-component-framework/wiki/docs/presos/PowerOfRandomIdentifiers.pdf)
identifier that guarantees there will be no collisions between it and other tags, and makes the
tags impossible to guess. Each tag is an arbitrary number of bytes long and is encoded using base 32
characters. Some example tags:
 * `#SX3TCS8X1LH7V0PW1MRSPR9K` is 15 bytes long
 * `#6C9PN1JMWXGD4L86DMLGBTR6DND649QV` is 20 bytes long
 * `#WAL39W7LH3YMVQDSVB77WSWKK5VTY6TFC7T83Q44` is 25 bytes long

