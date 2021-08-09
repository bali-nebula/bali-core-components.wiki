### Contents
 * [A-C](#Abstraction)
 * [D-H](#Decoder)
 * [I-N](#Index)
 * [O-R](#Option)
 * [S-Z](#Scalable)

#### Abstraction
An _abstraction_ is an abstract class which cannot be instantiated, but which defines methods that are inherited
by all concrete subclasses of the abstract class which themselves may be instantiated.

#### Access
The _access_ enumeration defines the three possible restrictions on how a variable may be accessed:
 * `$readOnly`: the variable can only be read and not updated
 * `$readWrite`: the variable can be read and updated
 * `$writeOnly`: the variable can only be written but not read (useful for passwords).

#### Account
An _account_ is setup for each user of the Bali Nebula™. Each account is tied to a PayPal™ account that is used
to buy the digital tokens that are used to pay for processing time and resources managed by the Bali Nebula™.

#### Angle
An _angle_ is an elemental component representing the mathematical concept of the same name. An angle
is limited to the range (`-π..π`] in radians or equivalently (`-180..180`] in degrees.

#### Argument
An _argument_ is a variable that is passed along when a message is sent to a target component. The value of the
argument is bound to the corresponding parameter defined in the method that is executed when a component receives
that message.

#### Aspect
An _aspect_ is a component that has meaning within the definition of a type. Each aspect has a `$description`
attribute that describes the role that the aspect plays for components of that type.

#### Association
An _association_ is a pairing of an elemental key and an associated value which is a component. Associations
are maintained by catalogs. An example of an association would be `$age: 18`.

#### Attribute
An _attribute_ of a component is a subcomponent that is referenced by one or more indices. Each index is
either a key to an association maintained by a catalog or a number in the range [1..size] specifying an
item in a collection of that size. An example of an attribute would be `customer[27, $name]` which would
return the name of the 27th customer in a list of customers.

#### Bag
A _bag_ is a shared collection of messages residing in the Bali Nebula™. Each bag is used to exchange
messsages between processes running in the Bali Nebula™. A bag is similar to a queue except that the
order in which the messages are retrieved from the bag is **random** instead of "first in first out"
(aka FIFO) as with a queue. A shared queue located in the cloud cannot both scale and ensure FIFO ordering
so a bag is used instead. Probability dictates that any given message won't reside in a bag for very long.

#### Binary
A _binary_ string is an elemental component representing an array of bytes. A binary string can be used
to capture binary data like images and videos.

#### Block
A _block_ is a tree structure containing the code that defines what should occur when that block is
executed by a processor within the Bali Virtual Machine™. Blocks are contained within control statements
and executed conditionally.

#### Boolean
A _boolean_ is an elemental pseudo-type consisting of the values `false` and `true`. These values actually
belong to the probability elemental type where `false` represents a probability of zero and `true` represents
a probability of one. The probability type becomes the boolean type when it is parameterized with
`($granularity: $boolean)`. 

#### Calculator
A _calculator_ is an instance of a utility class that performs mathematical calculations taking into
account the correct number of significant figures. It also properly handles the indeterminate forms
involving infinity and zero.

#### Catalog
A _catalog_ is a collection type that maintains a list of associations between key elements and their
associated component values. The associations within each catalog are sortable.

#### Certificate
A _certificate_ is a document that captures the information associated with a digital notary's public key.
It can be used to validate the authenticity of a contract that was digitally signed using the corresponding
notary's private key.

#### Chainable
A component whose type supports the _chainable_ interface can be concatenated with another component of the
same type. The result is another chainable component of the same type. The _chainable_ interface includes
the following function:
 * `concatenation(first: chainable, second: chainable): chainable`

#### Citation
A _citation_ is a document that is used to cite another document by specifying its unique identifier tag, its
version, and a digital digest that acts as a "fingerprint" of the cited document such that if that document
is changed, the digital digest won't match the changed version. This ensures that a cited document cannot be
messed with either intentionally or accidentally.

#### Class
A _class_ is a type which can be instantiated. It defines the interfaces, attributes, methods, and generated
events that an instance of the class supports. It also defines event handlers for the types of events that
instances of the class are interested in. Since a class is a type, it also supports the same aspects that
all types do.

#### Code
_Code_ is a tree structure containing the list of statements that define what the Bali Virtual Machine™ should
do when the code is executed by one or more processors. Code is usually contained within either a procedure or
a statement block. However, it may also appear within a text component. In either case, it appears within matching curly brackets (e.g. `{` and `}`).

#### Collection
The _collection_ abstraction defines the interfaces, attributes, methods, and generated events that all
concrete collection classes support. It also provides an implementation for the methods that are invariant
across all collection classes. The interfaces and methods focus on the management of a group of items that
are contained in the collection. Each item is a component.

#### Comment
A _comment_ is a type of statement that is used for documentation purposes only. It is ignored by the compiler
and the Bali Virtual Machine™. Comments can either be a single-line comment prefixed with `-- `, or a multi-line
comment bracketed with `/*` and `*/`. Multi-line comments can be nested allowing easy commenting out of large
sections of code.

#### Comparable
A component whose type supports the _comparable_ interface can be compared with any other component regardless
of type. The components can be checked to see if they are the same component, have the same attributes, or have
attributes that match a pattern. They can also be compared with respect to ordering while being sorted in a
sortable collection. The _comparable_ interface includes the following methods:
 * `comparable.comparedTo(that: component): [-1, 0, 1]`
 * `comparable.isEqualTo(that: component): boolean`
 * `comparable.isMatchedBy(pattern: component): boolean`

#### Comparator
A _comparator_ is an instance of a utility class that compares two components using a specific comparison
algorithm. The default algorithm enforces a "natural" ordering based on dictionary order of strings and
mathematical ordering of numbers. If the types of the two components being compared are different then the
type names are compared.

#### Component
Every type in the Bali Nebula™ ecosystem inherits directly or indirectly from the _component_ abstraction.
This abstraction defines the interfaces and methods that all components must support. It also provides an
implementation for the methods that are invariant across types. The interfaces and methods focus on the
meta-information about the component including any parameterization of the component.

#### Composite
A component whose type supports the _composite_ interface is constructed of other components. It defines
methods that allow its subcomponent attributes to be set and retrieved. This interface is supported by
some collections and some structures but not by any elemental types (by definition). The _composite_
interface includes the following methods:
 * `composite.getAttribute(key: element): component`
 * `composite.setAttribute(key: element, value: component): none`

#### Condition
A _condition_ is an expression in a control statement that determines which code block will be executed.
The value of the condition will be a boolean. All component types support a method that resolves their
value to a boolean value.

#### Configurator
A _configurator_ is an instance of a utility class that manages the storage and retrieval of configuration
information. The configuration is stored in any POSIX compliant filesystem.

#### Contract
A _contract_ is a digitally signed document that is stored in the Bali Nebula™. It is a binding contract with
an account whose signature can be validated by any process that accesses the contract. Because each contract
is digitally signed it cannot be modified or deleted at a later time. A new version of the document within a
contract may be "checked out" from the Bali Nebula™ and modified at will.

#### Controller
A _controller_ is an instance of a utility class that manages the state of a process. The possible states are
defined using a state machine and the controller restricts the transitions between states to only those allowed
by the state machine.

#### Credentials
_Credentials_ consist of a contract that can be used to authenticate a client with remote process. The remote
process generates a random "salt" tag and asks the client to digitally sign it. The remote process can then
validate the signed credentials using the client's public certificate.

#### Criteria
A _criteria_ is an expression in a control statement that determines which of a set of code blocks will be
executed. The desired code block will selected based on whether or not the option pattern for that code block
matches the specified criteria.

#### Decoder
A _decoder_ is an instance of a utility class that has the ability to encode and decode byte strings. Byte
strings are encoded using bases 2, 16, 32, and 64 encoding. Encoded strings can be decoded back into byte
strings.

#### Discrete
A component whose type supports the _discrete_ interface is able to return an integer value of itself. This
is useful when specifying sizes, indices, counters, etc. The _discrete_ interface includes the following
method:
 * `discrete.integer(): integer`

#### Document
A _document_ is a component (generally a catalog) that can be stored in the Bali Nebula™ as a POSIX compliant
text document. Most documents are parameterized with a type name, unique tag, and version string. When a
document is digitally signed it becomes an immutable contract.

#### Duplicator
A _duplicator_ is an instance of a utility class that can be used to duplicate any component. The duplicate
component captures the state of the original component in such a way that it won't change even when the
original component is modified.

#### Duration
A _duration_ is an elemental component representing a duration of time. The duration may be positive or
negative and any aspect of it from milliseconds to years may be retrieved as an integer.

#### Element
The _element_ abstraction defines the interfaces, methods, and generated events that all concrete element
classes support. It also provides an implementation for the methods that are invariant across all elemental
classes. Since an element is a primitive type it (by definition) has no subcomponents.

#### Encoding
The _encoding_ enumeration defines the possible encodings for a binary element:
 * `$base2`: chosen from the characters in `0..1`
 * `$base16`: chosen from the characters in `0..9` and `A..F`
 * `$base32`: chosen from the characters in `0..9`, `A..D`, `F..H`, `J..N`, `P..T` and `V..Z`
 * `$base64`: chosen from the characters in `0..9`, `A..Z`, `a..z`, `+`, `/` and `=`

#### Enumeration
An _enumeration_ is an enumerated type with predefined instances of that type. Each instance is a symbol
element. An attribute with an enumerated type may only be assigned the value of one of the instances of that
enumerated type.

#### Event
An _event_ is an aspect type whose instances are catalogs that define the types of events that can be published
by the type defining the events. Each event type has a unique tag attribute that can be used to subscribe to
that type of event. A type subscribes to an event type by defining an event handler for the event types that it
is interested in. When an event of a matching type is published the Bali Nebula™ automatically notifies all
instances of types that are interested in that event type by sending a notification message with the matching
event as an argument to each instance. The matching event handler is then executed for each instance.

#### Exception
An _exception_ is a catalog that captures the attributes associated with an error condition. When something
goes wrong while the Bali Virtual Machine™ is processing a message, an exception is "thrown" to be handled
by an exception handler somewhere else in the code. When an exception is successfully handled, the processing
can continue but when there is no exception handler that can handle the exception, the processing terminates
with an unhandled exception result.

#### Existence
The _existence_ enumeration defines the whether or not a type may be instantiated:
 * `$abstract`: an abstract type **cannot** be instantiated
 * `$concrete`: a concrete type **can** be instantiated

Each type has an `$existence` parameter that is chosen from the `/bali/enumerations/Existence` enumeration. The
default value for this parameter is `$concrete`.

#### Exportable
A component whose type supports the _exportable_ interface can be exported into various text formats including
HTML and Bali Document Notation™ (BDN), and optionally stored in a POSIX compliant filesystem. An optional
indentation level specifying how many additional levels each line of the output should be indented in the
resulting text. A URI for a style sheet must be specified when exporting HTML. The _exportable_ interface
includes the following methods:
 * `exportable.toBDN(indentation: discrete): text`
 * `exportable.toDocument(): text`
 * `exportable.toHTML(style: reference): text`

#### Expression

#### Formatter

#### Function

#### Generator

#### Granularity

#### Handler

#### HSM

#### HTML

#### Index

#### Interface

#### Iterator

#### Key

#### List

#### Literal

#### Logical

#### Message

#### Method

#### Moment

#### Name

#### Narrative

#### Notary

#### Note

#### Number

#### Numerical

#### Option

#### Parameter

#### Parent

#### Parser

#### Pattern

#### Percent

#### Permission

#### Primitive

#### Probability

#### Procedural

#### Procedure

#### Protocol

#### Queue

#### Range

#### Recipient

#### Reference

#### Reflective

#### Response

#### Result

#### Scalable

#### Sequential

#### Set

#### Signature

#### Slot

#### Sortable

#### Sorter

#### Source

#### SSM

#### Stack

#### Statement

#### String

#### Structure

#### Symbol

#### Tag

#### Template

#### Text

#### Token

#### Tree

#### Type

#### Validator

#### Value

#### Variable

#### Version

#### Visibility

#### Visitor

