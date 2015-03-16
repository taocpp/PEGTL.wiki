The PEGTL includes several parts that go beyond the core library functionality.

They are included both for convenience and to show how certain things can be done with the PEGTL.

## Notice

All feedback is highly welcome, in particular whether more sub-rules to serve as attachment points for actions are required.

Similarly, if you have written a grammar with the PEGTL that might be generally useful, you are welcome to contribute it for inclusion in future versions.

For all questions and remarks contact us at **pegtl (at) colin-hirsch.net**.

## Contents

* [Contrib](#contrib)
* [Examples](#examples)

## Contrib

###### `pegtl/contrib/abnf.hh`

* Core ABNF rules according to RFC 5234.
* Ready for production use.

###### `pegtl/contrib/http.hh`

* HTTP 1.1 grammar according to RFC 7230.
* This is still experimental.

###### `pegtl/contrib/json.hh`

* JSON grammar according to RFC 7159 (for UTF-8 encoded JSON only).
* Ready for production use.

###### `pegtl/contrib/raw_string.hh`

* Grammar rules to parse Lua-5.1-style long literals.
* An *opening long bracket of level n* is defined as an opening square bracket followed by *n* equal signs followed by another opening square bracket. So, an opening long bracket of level 0 is written as `[[`, an opening long bracket of level 1 is written as `[=[`, and so on.
* A *closing long bracket* is defined similarly; for instance, a closing long bracket of level 4 is written as `]====]`.
* A *long literal* starts with an opening long bracket of any level and ends at the first closing long bracket of the same level. It can contain any text except a closing bracket of the same level.
* Literals in this bracketed form can run for several lines, do not interpret any escape sequences, and ignore long brackets of any other level.
* For convenience, when the opening long bracket is immediately followed by a newline, the newline is not included in the string.
* Ready for production use.

###### `pegtl/contrib/unescape.hh`

This file does not contain a grammar, but rather:

* Utility functions frequently needed to unescape escape-sequences.
* Action classes that perform unescaping of escape-sequences.

###### `pegtl/contrib/uri.hh`

* URI grammar according to RFC 3986.
* This is still experimental.

## Examples

###### `examples/calculator.cc`

A simple calculator with many operators that shows how to use actions with a grammar that directly perform a calculation with correct operator precedence.

###### `examples/dynamic_match.cc`

Shows how to use a custom parsing rule to match strings that were previously matched by other grammar rules, i.e. how to match dynamic strings.

###### `examples/expression.cc`

Similar to calculator but builds a kind of AST that respects operator precedence rather than directly calculating the result.

###### `examples/hello_world.cc`

Minimal parser-style "hello world" example.

###### `examples/json_parse.cc`

Shows how to use the custom error messages defined in `json_errors.hh` with the `pegtl/contrib/json.hh` grammar to parse command line arguments as JSON data.

###### `examples/json_build_one.cc`

Extends on `json_parse.cc` by parsing JSON files into generic JSON data structures using the "[switching-style](Switching-Style)" of managing the actions and states.

###### `examples/json_build_two.cc`

Extends on `json_parse.cc` by parsing JSON files into generic JSON data structures using a single monolithic state and action for the entire parsing run.

###### `examples/lua53_parse.cc`

Parses all files passed on the command line with a slightly experimental grammar that should correspond to the Lua 5.3 lexer and parser.

###### `examples/mmap_test.cc`

Simple `cat` replacement to test the included `mmap(2)`-based file reader on platforms that support it.

###### `examples/modulus_match.cc`

Shows how to implement a simple custom parsing rule with the simplified calling convention.

###### `examples/read_test.cc`

Simple `cat` replacement to test the included `fread(3)`-based file reader.

###### `examples/s_expression.cc`

Grammar for a toy-version of S-expressions that shows how to include other files during a parsing run.

###### `examples/unescape.cc`

Uses the building blocks from `pegtl/contrib/unescape.hh` to show how to actually unescape a string literal with various typical escape sequences.

###### `examples/uri_trace.cc`

Shows how to use the included tracer control, here together with the URI grammar from `pegtl/contrib/uri.hh`.
