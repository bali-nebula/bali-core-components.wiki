### Contents
 * [`A - C`](#Abstraction)
 * [`D - H`](#Discrete)
 * [`I - N`](#Imaginary)
 * [`O - R`](#Operation)
 * [`S - Z`](#Scalable)

### Abstraction
An _abstraction_ is an abstract class which cannot be instantiated. An abstraction defines the messages and
functions that must be implemented by all concrete subclasses of the abstract class.
To view the type definition for an abstraction click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Access
The _access_ enumeration defines the three possible restrictions on how a variable may be accessed:
 * `$readOnly`: the variable can only be read and not updated
 * `$readWrite`: the variable can be read and updated
 * `$writeOnly`: the variable can only be written but not read (useful for passwords).
To view the type definition for the access enumeration click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Account
An _account_ is setup for each user of the Bali Nebula™. Each account is tied to a PayPal™ account that is used
to buy the digital tokens that are used to pay for processing time and resources managed by the Bali Nebula™.

### Ancestry
The _ancestry_ of a component is the list of type names from which the component inherits its functionality. The
matriarch of all components is the `/nebula/abstractions/Component` type.
```
[
    /nebula/abstractions/Component
    /nebula/abstractions/Collection
    /nebula/collections/Set
]   ! the ancestry for the set [1, 2, 3, 4, 5]
```

### Angle
An _angle_ is an elemental component representing the mathematical concept of the same name. An angle
is limited to the range (`-π..π`] in radians or equivalently (`-180..180`] in degrees.
```
~π
~90($units: $degrees)
```

To view the language syntax for an angle click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Argument
An _argument_ is a variable that is passed along when a message is sent to a target component. The value of the
argument is bound to the corresponding parameter defined in the method that is executed when a component receives
that message.

### Aspect
An _aspect_ is a component that has meaning within the definition of a type. Each aspect has a `$description`
attribute that describes the role that the aspect plays for components of that type.
To view the type definition for an aspect click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Association
An _association_ is a primitive type that pairs an elemental key with an associated component value. Associations
are maintained by catalogs. An example of an association would be `$age: 18`.
```
$name: "Adams"
$age: 42($units: $years)
```

To view the language syntax for an association click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#components).

### Attribute
An _attribute_ of a component is a subcomponent that is referenced by one or more indices. Each index is
either a key to an association maintained by a catalog or a number in the range [1..size] specifying an
item in a collection of that size. An example of an attribute which would return the name of the 27th
customer in a list of customers is:
```
customer[27, $name]
```

To view the language syntax for an attribute click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).
To view the type definition for an attribute click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Bag
A _bag_ is a shared collection of messages residing in the Bali Nebula™. Each bag is used to exchange
messsages between processes running in the Bali Nebula™. A bag is similar to a queue except that the
order in which the messages are retrieved from the bag is **random** instead of "first in first out"
(aka FIFO) as with a queue. A shared queue located in the cloud cannot both scale and ensure FIFO ordering
so a bag is used instead. Probability dictates that any given message won't reside in a bag for very long.

### Binary
A _binary string_ is an elemental string component representing an array of bytes. A binary string can be used
to capture binary data like images and videos.
```
'1011010111010100'($encoding: $base2)
'2STVS5X9AB5P136G10MSFX2AHBV4JC0DLJD66'  ! default is base 32
```

To view the language syntax for a binary string click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#strings).

### Block
A _block_ is a tree structure containing the code that defines what should occur when that block is
executed by the Bali Virtual Machine™. Blocks are contained within control statements
and executed conditionally.
```
{
    $total := total + credit
}
```

To view the language syntax for a block click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### Boolean
A _boolean_ is an elemental pseudo-type consisting of the values `false` and `true`. These values actually
belong to the probability elemental type where `false` represents a probability of zero and `true` represents
a probability of one. The probability type becomes the boolean type when it is parameterized with
`($granularity: $boolean)`. 

### Catalog
A _catalog_ is a collection type that maintains a sequence of associations between key elements and their
associated component values. The associations within each catalog may be sorted or reordered.
```
[
    $type: /nebula/elements/Probability/v1($granularity: $boolean)
    $visibility: $private
    $default: false
]
```

To view the language syntax for a catalog click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#collections).

### Certificate
A _certificate_ is a document that captures the information associated with a digital notary's public key.
It can be used to validate the authenticity of a contract that was digitally signed using the corresponding
notary's private key.

### Chainable
Two components whose type implements the _chainable_ function library can be concatenated together.  The
result is another chainable component of the same type.
To view the functions defined by the chainable library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Libraries.jpg).

### Citation
A _citation_ is a document that is used to cite another document by specifying its unique identifier tag, its
version, and a digital digest that acts as a "fingerprint" of the cited document such that if that document
is changed, the digital digest won't match the changed version. This ensures that a cited document cannot be
messed with either intentionally or accidentally.
```
[
    $protocol: v2
    $tag: #HSPJ9GJ347D6D294YS0R6TQW33GDCSRS
    $version: v1
    $digest: '
        4N4VC1SWN3VWWX3QDH0AJD1MNQ7MNPK7VX0RHLLV376B5RZML0Q7Z05SAR11
        2PJFZXMX5JSTZ9R5XRHRQMXG95BRWTB74LYXTAXT1P8
    '
]($type: /nebula/notary/Citation/v1)
```

### Class
A _class_ is a type which can be **explicitly** instantiated and combines the aspects of both the primitive
type and the structure type. It defines the libraries, interfaces, functions, messages, methods, attributes,
and generated events that an instance of the class supports. It also defines event handlers for the types of
events that instances of the class are interested in.
To view the type definition for a class click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Code
_Code_ is a tree structure containing the list of statements that define what the Bali Virtual Machine™ should
do when the code is executed by one or more processors. Code is usually contained within either a procedure or
a statement block. However, it may also appear within a text component. In either case, it appears within matching curly brackets (e.g. `{` and `}`).
To view the language syntax for code click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### Collection
The _collection_ abstraction defines the interface and additional messages that all concrete collection
classes support.  It also provides the method implementations that are invariant across all collection
classes. The messages defined in the collection class focus on the management of the items that make up
the collections. The items in a collection are components.
To view the language syntax for a collection click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#collections).

### Comment
A _comment_ is a type of statement that is used for documentation purposes only. It is ignored by the compiler
and the Bali Virtual Machine™. Comments can either be a single-line comment prefixed with `! `, or a multi-line
comment bracketed with `!>` and `<!`. Multi-line comments can be nested allowing easy commenting out of large
sections of code.
```
! This is a single line comment

!>
This is a multiline comment block
<!
```

To view the language syntax for a comment click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#documentation) and

### Comparator
A _comparator_ is an instance of a utility class that compares two components using a specific comparison
algorithm. The default algorithm enforces a "natural" ordering based on dictionary order of strings and
mathematical ordering of numbers. If the types of the two components being compared are different then the
type names are compared.

### Component
Every type in the Bali Nebula™ ecosystem inherits directly or indirectly from the _component_ abstraction.
This abstraction defines the interfaces and methods that all components must support. It also provides an
implementation for the methods that are invariant across types. The interfaces and methods focus on the
meta-information about the component including any parameterization of the component.
To view the language syntax for a component click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#components).

### Composite
A _composite_ type implements the structural interface and consists of attributes made of other components.
To view the type definition for a composite click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Composites.jpg).

### Condition
A _condition_ is an expression in a control statement that determines which code block will be executed.
The value of the condition will be a boolean. All component types support a method that resolves their
value to a boolean value.
To view the language syntax for a condition within a control statement click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### Continuous
A component whose type implements the _continuous_ function library has a value which can be converted into a
real number value.
To view the functions defined by the continuous library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Libraries.jpg).

### Contract
A _contract_ is a digitally signed document that is stored in the Bali Nebula™. It is a binding contract with
an account whose signature can be validated by any process that accesses the contract. Because each contract
is digitally signed it cannot be modified or deleted at a later time. A new version of the document within a
contract may be "checked out" from the Bali Nebula™ and modified at will.

### Credentials
_Credentials_ consist of a contract that can be used to authenticate a client with remote process. The remote
process generates a random "salt" tag and asks the client to digitally sign it. The remote process can then
validate the signed credentials using the client's public certificate.

### Criteria
A _criteria_ is an expression in a control statement that determines which of a set of code blocks will be
executed. The desired code block will selected based on whether or not the option pattern for that code block
matches the specified criteria.
To view the language syntax for the criteria within a control statement click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### Discrete
A component whose type implements the _discrete_ function library has a value which can be converted into a
integer number value. This is useful when specifying sizes, indices, counters, etc.
To view the functions defined by the discrete library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Libraries.jpg).

### Document
A _document_ is a component (generally a catalog) that can be stored in the Bali Nebula™ as a POSIX compliant
text document. Most documents are parameterized with a type name, unique tag, and version string. When a
document is digitally signed it becomes an immutable contract.

### Duplicator
A _duplicator_ is an instance of a utility class that performs a deep copy of a component. Since all element
types are immutable they need not be copied. The resulting copy will not be affected by subsequent changes to
the original component.

### Duration
A _duration_ is an elemental component representing a duration of time. The duration may be positive or
negative and any aspect of it from milliseconds to years may be retrieved as an integer.
```
~P5W  ! 5 weeks
~P6Y5M4DT3H2M1S  ! 6 years, 5 months, 4 days, 3 hours, 2 minutes and 1 second
```

To view the language syntax for a duration click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Element
The _element_ abstraction defines the interfaces, methods, and generated events that all concrete element
classes support. It also provides an implementation for the methods that are invariant across all elemental
classes. Since an element is a primitive type it (by definition) has no subcomponents.
To view the language syntax for an element click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Encoding
The _encoding_ enumeration defines the possible encodings for a binary element:
 * `$base2`: chosen from the characters in `0..1`
 * `$base16`: chosen from the characters in `0..9` and `A..F`
 * `$base32`: chosen from the characters in `0..9`, `A..D`, `F..H`, `J..N`, `P..T` and `V..Z`
 * `$base64`: chosen from the characters in `0..9`, `A..Z`, `a..z`, `+`, `/` and `=`

### Enumeration
An _enumeration_ is an enumerated type with predefined instances of that type. Each instance is a symbol
element. An attribute with an enumerated type may only be assigned the value of one of the instances of that
enumerated type.
To view the type definition for an enumeration click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Event
An _event_ is an aspect of a type whose instances are catalogs that define the types of events that can be
published by the type defining the events. Each event type has a unique tag attribute that can be used to
subscribe to that type of event. A type subscribes to an event type by defining an event handler for the
event types that it is interested in. When an event of a matching type is published the Bali Nebula™
automatically notifies all instances of types that are interested in that event type by sending a
notification message with the matching event as an argument to each instance. The matching event handler
is then executed for each instance.
To view the type definition for an event click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Exception
An _exception_ is a catalog that captures the attributes associated with an error condition. When something
goes wrong while the Bali Virtual Machine™ is processing a message, an exception is "thrown" to be handled
by an exception handler somewhere else in the code. When an exception is successfully handled, the processing
can continue but when there is no exception handler that can handle the exception, the processing terminates
with an unhandled exception result.

### Existence
The _existence_ enumeration defines the whether or not a type may be instantiated:
 * `$abstract`: an abstract type **cannot** be instantiated
 * `$concrete`: a concrete type **can** be instantiated

Each type has an `$existence` parameter that is chosen from the `/nebula/enumerations/Existence` enumeration. The
default value for this parameter is `$concrete`.

### Expression
An _expression_ is part of a statement that results in a value that is used by the Bali Virtual Machine™ when
evaluating the statement. Expressions may be recursive and fairly complex.
To view the language syntax for an expression click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#expressions).

### Formatter
A _formatter_ is an instance of a utility class that formats a component into a text document.

### Function
A _function_ is a type of expression that takes a sequence of parameters and returns a new component as its
result. The Bali Virtual Machine™ implements a set of intrinsic functions which are called when a function
is encountered in an expression.
```
cosine(angle)
later(yesterday, ~P1W)
```

To view the language syntax for a function within an expression click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#expressions).
To view the type definition for a function click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Handler
A _handler_ defines the code that should be automatically executed by the Bali Virtual Machine™ when something
of interest occurs. An exception handler is a code block that is executed when an exception matching the handler
criteria is thrown. An event handler is a procedure containing code that is executed when an event of interest
was published by another process. Handlers are defined as part of a type definition.
To view the type definition for an event handler click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### HSM
A _hardware security module_ (HSM) is a physically separate and secure module that is used for performing
security related operations in a way that cannot be tampered with. It can be used for digitally signing or
encrypting a document.
To view the documentation on the Bali Digital Notary™ click
[here](https://github.com/bali-nebula/specifications-digital-notary/wiki).

### HTML
_HyperText Markup Language_ (HTML) is the format used by most web sites for capturing web content. A browser
turns an HTML document into a graphical representation which is displayed to the user. Every document within
the Bali Nebula™ can be transformed into its corresponding HTML format.

### Imaginary
An _imaginary_ number is a floating point number that is the imaginary part of a complex number.

### Index
An _index_ or list of _indices_ is used to traverse a composite structure to retrieve or set a specific
attribute within that structure. An index may be any type of element.
To view the language syntax for indices click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#expressions).

### Interface
An _interface_ is a document that defines a set of messages that one or more types support as well as
the types of events that may be published by instances of those types. For each message the interface
defines the symbol for the message and the parameters that are expected to be passed with each instance
of the message.
To view the type definition for an interface click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Iterator
An _iterator_ is a component that can be used to iterate through a sequence of items. The iterator is not
allowed to modify the sequence over which it is iterating.
To view the type definition for the iterator abstract type click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Components.jpg).

### Key
A _key_ is an element that is part of an association. It is associated with a value that can be any component.
The key is often used to lookup the associated value in a catalog.

### Library
A _library_ is a document that defines a set of functions that one or more types support.  For each function
the library defines the symbol for the function and the parameters that are expected to be passed on each
call to the function.
To view the type definition for a library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### List
A _list_ is a collection type that maintains a sequence of items, each item being a component.
The items within each list may be sorted or reordered.
```
[1, 2, 3]
[
    $alpha
    $beta
    $gamma
    $delta
]
```

To view the language syntax for a list click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#collections).

### Logical
A component whose type implements the _logical_ function library supports boolean logic.
To view the functions defined by the logical library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Libraries.jpg).

### Message
A _message_ is an aspect that captures the symbol and argument values that are being passed to an instance
of a type. A received message causes the operation or function with the same symbol to be executed.
To view the type definition for a message click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Method
Each _method_ is an aspect of a type defining the procedure that should be executed when an instance of the
type receives the message associated with the method.
To view the type definition for a method click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Moment
A _moment_ is an elemental component representing a moment in time at a specific location in the world.
```
<1980-04-01>   ! April Fool's Day 1980
<2018-08-24T17:30>   ! 5:30pm on August 24th, 2018
<2017-12-30T13:38:35.726>($country: "Spain", $region: "Catalonia", $city: "Barcelona")   ! includes location
```

To view the language syntax for a moment click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Moniker
A _moniker_ is an string component representing a globally unique name in a hierarchical name space.
```
/bali
/acme/parts/Widget/v2.13
```

To view the language syntax for a moniker click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#strings).

### Narrative
A _narrative_ is a string component that spans multiple lines. A text narrative may contain
embedded procedures which are executed each time the text narrative is accessed and each
procedure is replaced by the result of the executed procedure. This is an efficient way to
implement document templates.
```
"
    This is a narrative containing
    both "double" and 'single' quotes,
    and embedded code {version}.
"
```

To view the language syntax for a narrative click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#strings).

### Node
A _node_ is a part of a tree structure that is used to represent the code to be executed by the
Bali Virtual Machine™.
To view the type definition for a node click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Composites.jpg).

### Notary
A _notary_ is used to digitally sign (notarize) a document in a way that can easily be validated at a
future time. If the document is later modified, the digital signature will no longer match the notarized
document.
To view the documentation on the Bali Digital Notary™ click
[here](https://github.com/bali-nebula/specifications-digital-notary/wiki).

### Note
A _note_ is a single line comment. It may show up as a statement in a procedure, or tacked on to the end of
a component.
```
$answer: 42  ! obviously!
```

To view the language syntax for a note click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#documentation).

### Number
```
42           ! integer
1.23E-56     ! pure real number
-5i          ! pure imaginary number
(-3, 4i)     ! complex number in rectangular form
(1 e^~2.3i)  ! complex number in polar form
e            ! Euler's constant
φ            ! the golden mean
∞            ! infinity
```

To view the language syntax for a number click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Numerical
A component whose type implements the _numerical_ function library extends the set of scalable
functions to include conjugation, multiplication, division, and exponentiation.
To view the functions defined by the numerical library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Libraries.jpg).

### Operation
Each _operation_ is an aspect of a type defining the parameters that may be passed with a message to an instance
of the type. Each operation has a unique symbol identifying the message.
To view the type definition for an operation click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Option
An _option_ is an expression in a control statement that evaluates to a pattern that is used to determine
whether or not its associated code block will be executed. If the resulting pattern matches the result of the
criteria expression then the code block will be executed.
```
select color from $red do {
    $actual := speed + dopler
} $blue do {
    $actual := speed - dopler
} else {
    $actual := speed
}
```

In this example the value of the `color` variable is used as the criteria and the `$red` and `$blue` symbols
are the options to be matched.
To view the language syntax for an option within a select control statement click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### Parameter
A _parameter_ is an association that qualifies the state of the component to which it is attached. Parameters
are shown within parentheses as a catalog appended to the component.
```
125($units: $meters)
/nebula/elements/Probability/v1($granularity: $boolean)
<2017-12-30T13:38:35.726>($country: "Spain", $region: "Catalonia", $city: "Barcelona")
[
    $tag: #MQRJJP53FWSD1JRYTSLDBC4369F8TD3V
    $type: $alert
    $message: "The perimeter has been breached!"
]($type: /acme/types/Message/v3.51)
```

To view the language syntax for a catalog of parameters click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#components).
To view the type definition for a parameter click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Parent
The _parent_ attribute of a type specifies another type from which the type inherits attributes and behavior.
If no parent attribute is specified the `/nebula/abstractions/Component/v1` type is the default type. Note, the
`/nebula/abstractions/Component/v1` type has **no** parent type since it is the root of the type hierarchy.
To view the type definition containing the parent attribute click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Parser
A _parser_ is an instance of a utility class that parses a text document and returns the corresponding
component.

### Pattern
A _pattern_ is an elemental component representing a
[regular expression](https://en.wikipedia.org/wiki/Regular_expression) that can be used to attempt to
match the Bali Document Notation™ format of a component.
To view the language syntax for a pattern click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Percentage
A _percentage_ is an elemental component representing the percentage of something.
To view the language syntax for a percentage click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Permission
A _permission_ is an attribute within a permissions document that specifies which role may access and/or
update a specified document. Each document that is maintained by the Bali Nebula™ has an associated
permissions document.

### Polarized
A component whose type implements the _polarized_ interface may have negative values.
To view the messages supported by the polarized interface click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Interfaces.jpg).

### Primitive
A _primitive_ is a type which can only be **implicitly** instantiated from a literal Bali Document Notation™
source string or as the result of an intrinsic function call.  A primitive type defines the libraries,
interfaces, functions, messages and methods implementing the messages that an instance of the primitive type
supports.
To view the type definition for a primitive click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Probability
A _probability_ is an elemental component representing the probability of some event. The values are in the
range [`0..1`] with zero being impossible (`false`) and one being certain (`true`). A probability may be
parameterized to only allow the boolean values of `false` and `true`.
To view the language syntax for a probability click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Procedure
A _procedure_ is a primitive type that maintains the code that is executed by the Bali Virtual Machine™ when
the message or function associated with the procedure is processed.
To view the language syntax for a procedure click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### Protocol
A _protocol_ defines the version of the security algorithms used by the Bali Digital Notary™. As better security
algorithms are developed and security issues addressed, the protocol version will be incremented over time.
To view the documentation on the Bali Digital Notary™ click
[here](https://github.com/bali-nebula/specifications-digital-notary/wiki).

### Queue
A _queue_ is a collection type that maintains a sequence of items, each item being a component. The items in
the queue are removed in the order in which they were added (first in first out).
```
[
    $alpha
    $beta
    $gamma
    $delta
]($type: /nebula/collections/Queue/v1)
```

The Bali Document Notation™ for a queue looks like a list but is parameterized with an explicit type.
To view the type definition for a queue click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Collections.jpg).

### Quote
A _quoted string_ is a string component representing a string of characters on a single line delimited
by double quotes.
```
"This is a single line text string."
```
To view the language syntax for a quoted string click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#strings).

### Radial
A component whose type implements the _radial_ library functions supports the standard trigonometric
operations.
To view the messages supported by the radial library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Libraries.jpg).

### Range
A _range_ is a collection type that specifies the two endpoints of a range of items. The first and last
values are components. Integer ranges may be iterated over.
```
[..]      ! all reals
[<..<]    ! all integers
[0..<]    ! whole numbers
[<..-1]   ! negative integers
[1..size]
["A".."F"]
[$red..$green]
[<1962>..<2022>]   ! sixty years
```

To view the language syntax for a range click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#collections).

### Real
An _real_ number is a floating point number that is the real part of a complex number.

### Recipient
The _recipient_ is the part of an evaluate statement that receives the result of the expression evaluation.
The recipient may either be a symbol representing the variable in which to store the result, or it may
refer to an attribute of a composite component. If the latter, the value of the attribute is updated with
the result of the evaluation. If no recipient is specified in the statement, the result of the procedure is
set to the result of the evaluation.

To view the language syntax for a recipient click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### Resource
A _resource_ is an elemental component representing a [universal resource identifier](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) (URI). A resource consists of the following parts:
 * _scheme_ - the protocol or type of resource
 * _authority_ - the company or person that maintains the resource
 * _path_ - a unique name for the resource
 * _query_ - optional criteria to constrain the resulting resource
 * _fragment_ - an optional identifier refering to a fragment of the resource

To view the language syntax for a resource click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Response
The _response_ to a message will be a component that is either the result of the processing or an exception
if one was thrown by the Bali Virtual Machine™ during processing and not handled by and matching handler.

### Result
The _result_ of an intrinsic function call or of the processing that occurred within the Bali Virtual Machine™
when a message was sent to a component is always a component. If the message processing is not expected to
return a result, the `none` component is returned.

### Role
A _role_ identifies a group of accounts that have similar duties and permissions to act upon the documents
that are managed by the Bali Nebula™. A role ties one or more accounts to a permissions document. A permissions
document ties one or more documents to a role.

### Scalable
A component whose type implements the _scalable_ function library supports a limited set of numerical
functions including inversion, addition, subtraction, and multiplication by a factor.
To view the functions defined by the scalable library click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Libraries.jpg).

### Sequence
A _sequence_ is an ordered collection of components contained within a document. Each sequence of components
is either a catalog or list that is surrounded by square brackets '[' and ']'.
To view the language syntax for a sequence click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#collections).

### Sequential
A component whose type implements the _sequential_ interface consists of a sequence of items that have a
consistent, though possibly random, order.
To view the messages supported by the sequential interface click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Interfaces.jpg).

### Set
A _set_ is an ordered collection type that maintains a sequence of items, each item being a unique component.
The items in the set are maintained in their "natural" order regardless of the order they were added to the set.
```
[
    $alpha
    $beta
    $delta
    $gamma
]($type: /nebula/collections/Set/v1)
```

The Bali Document Notation™ for a set looks like a list but is parameterized with an explicit type.
To view the type definition for a set click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Collections.jpg).

### Signature
A _digital signature_ is a binary string that is added to a contract when an account is notarizing a document.
The digital signature could only have been created by the account and may be validated by any person or process
at any time using the public certificate associated with the notary key that was used to notarize the document.
```
    $signature: '
        S0YQ9Q5JYJMAFCGR39BV0JN7JQ1LJWCFR8D4QK761SVZ1S80AKNVNBR54VB9
        WBS080MYA7N443WD4SVDA32814QD03TFG623NV91T0H
    '
```
To view the documentation on the Bali Digital Notary™ click
[here](https://github.com/bali-nebula/specifications-digital-notary/wiki).

### Slot
A _slot_ is the space between items in a sequence that is being iterated over. An iterator is always positioned
in a slot between items so that it can retrieve either the previous item (before the slot) or the next item
(after the slot). When an iterator moves forward or backward it jumps from slot to slot.
```
     [item 1] . [item 2] . [item 3] ... [item N]
   ^          ^          ^          ^            ^
 slot 0     slot 1     slot 2     slot 3       slot N
```

To view the type definition for an iterator click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Components.jpg).

### Sortable
A component whose type implements the _sortable_ interface is a sequence whose items may be sorted using
either the default "natural" ordering or using a custom comparable.
To view the messages supported by the sortable interface click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Interfaces.jpg).

### Sorter
A _sorter_ is an instance of a utility class that is able to sort a component that implements the
 _sortable_ interface.
To view the type definition for a sorter click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Agents.jpg).

### SSM
A _software security module_ (SSM) is a software-based secure module that is used for testing instead of a
hardware security module (HSM). A SSM is not secure and should only be used for testing purposes.
To view the documentation on the Bali Digital Notary™ click
[here](https://github.com/bali-nebula/specifications-digital-notary/wiki).

### Stack
A _stack_ is a collection type that maintains a sequence of items, each item being a component. The items in
the stack are removed in the reverse order (last in first out) in which they were added. It operates like a
stack of plates.
```
[
    $delta
    $gamma
    $beta
    $alpha
]($type: /nebula/collections/Stack/v1)
```

The Bali Document Notation™ for a queue looks like a list but is parameterized with an explicit type.
To view the type definition for a queue click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Collections.jpg).

### Statement
A _statement_ is a generally a tree structure containing a main clause and an optional exception handler
clause. The main clause is executed by the Bali Virtual Machine™ and if an exception is thrown during the
execution, the exception handler clause is traversed looking for a matching exception pattern. The
associated handler code block is executed if the pattern matches. A comment also qualifies as a statement
but it has no effect on the Bali Virtual Machine™.
To view the language syntax for a statement click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#procedures).

### String
The _string_ abstraction defines the library and interface that all concrete string classes support.
It also provides the method implementations that are invariant across all string classes. The messages
defined in the interface focus on the access to the characters and numbers that make up the strings.
To view the type definition for a string click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Elements.jpg).

### Structure
A _structure_ is a type which can be **explicitly** instantiated.  It defines the attributes and events
that an instance of the structure supports. It also defines event handlers for the types of events that
instances of the structure are interested in.
To view the type definition for a structure click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Symbol
A _symbol_ is an elemental component representing a symbol for a variable, function, message, etc.
```
$result
$Concatenation
$phase
```

To view the language syntax for a symbol click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Tag
A _symbol_ is an elemental component representing a randomly generated unique identifier.
```
#9V2AKA04   ! locally unique
#TC0BX62YPTNX76LNLC   ! globally unique
#L31HGDH3KQRD78XCMBPPMV2XQT9PP39W   ! galactically unique
```

To view the language syntax for a tag click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#elements).

### Template
A _template_ is a catalog that acts as a template for another catalog or document. The attributes in the
template are used to seed the attributes in the new catalog or document.

### Token
A _token_ is a fraud-proof version of digital money associated with a PayPal™ account. A user of the
Bali Nebula™ must purchase tokens via PayPal™ to pay for processing time and resources managed by the
Bali Nebula™.

### Type
A _type_ is the abstract parent type of all enumerations, libraries, interfaces, primitives, structures
and classes.  It defines the attributes that all type definitions have in common.
To view the type definition for all these types click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Types.jpg).

### Value
A _value_ is an element, range, sequence or procedure. A parameterized value is the definition of a component.
To view the language syntax for a value click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#collections).

### Variable
A _variable_ is an expression that returns the value associated with a symbol. The name of the variable is the
same as the symbol without the leading "$" character.
To view the language syntax for a variable click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#collections).

### Version
A _version string_ is an elemental string component representing the version of something, usually a notarized
contract. A version string consists of one or more integer version levels separated by the "." character. Each
version level must be greater than zero.
```
v1         ! includes major version number only
v2.54      ! includes minor version number also
v27.3.12   ! includes patch version number also
```

To view the language syntax for a version string click
[here](https://github.com/bali-nebula/specifications/wiki/Language-Specification#strings).

### Visibility
The _visibility_ enumeration defines the whether or not an aspect of a type is publicly visible:
 * `$private`: the aspect **is not** visible outside the type definition
 * `$public`: the aspect **is** visible outside the type definition
To view the type definition for the visibility enumeration click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Aspects.jpg).

### Visitor
A _visitor_ is a component that can be used to visit each item in a composite structure performing some
type specific task on each item. This approach separates the tasks from the composite structure following
the [visitor design pattern](https://en.wikipedia.org/wiki/Visitor_pattern).
To view the type definition for the visitor abstract type click
[here](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Components.jpg).

