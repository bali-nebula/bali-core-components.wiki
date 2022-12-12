<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Strings
Strings are elemental types that are strings of characters or numbers. Substrings may be accessed
using an iterator.

The following UML class diagram shows a high-level view of the string component types.

![Strings](https://raw.githubusercontent.com/wiki/bali-nebula/bali-core-components/docs/images/Strings.jpg)

Abstract type names are _italicized_ whereas concrete type names are not.

### String Types

##### Binary String
A binary element represents a binary byte string encoded in base 2, 16, 32 (default) or 64 string
format and embedded within **single** quotes. Binary elements can be iterated over and support
bit-wise logic operations and chaining. Some example binary strings:
 * `'1011010111010100'($encoding: $base2)`
 * `'6005A83680047804A049D8018002'($encoding: $base16)`
 * `'2STVS5X9AB5P136G10MSFX2AHBV4JC0DLJD66'`
 * `'gV2qMVdiG7XYRSqV6jg='($encoding: $base64)`

##### Global Name
A name element resides in a global directory structure that uses standard filesystem
notation (e.g. `/bali/types/List/v1`) to reference documents stored in the Bali Nebula™ in
Bali Document Notation™. Name elements can be iterated over and support chaining. Some global
names:
 * `/bali/collections/Queue/v1`
 * `/acme/accounting/reports/2019/Q3/v1.4`
 * `/acme/accounting/transactions/MXLTJVCBAHRF2WJF5RTLL4A2VZDXLY0R`

##### Symbol
A symbol element is used to refer to a symbol in Bali Document Notation™. Symbol elements can be
iterated over. Some example symbols:
 * `$first`
 * `$target`
 * `$type`

##### Text String
A text element supports both inline text strings and format preserving blocks of text
each embedded in **double** quotes. A block of text begins with a double quote followed by an
EOL character and is terminated by an EOL character followed by a double quote. Any character
including double quotes may be part of a text block. Text elements can be iterated over and support
chaining. Some example text strings:
 * `"This is a text string."`
 *
    ```
    "
        This is a multiline text block containing
        both "double" and 'single' quotes.
    "
    ```

##### Version String
A version element represents a version string (e.g. `v1.2.3`) in a way that makes it easy to
manipulate specific version levels and enforces ordinal numbering of each level (i.e. no zeros
allowed). Version elements can be iterated over. Some example version strings:
 * `v1` is a major release
 * `v2.43` is a minor release
 * `v31.2.6` is a bug patch

