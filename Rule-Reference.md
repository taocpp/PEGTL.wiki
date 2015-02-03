The following tables contain brief descriptions of all PEGTL rule and combinator classes.

The information about how much input is consumed by the rules only applies to when the rules succeed; rules that do not succeed never consume any input.

## Equivalence

Some rule classes are said to be *equivalent* to a combination of other rules.
These rules are not completely equivalent to the shown definition because that is not how they are implemented, therefore:

- Rule equivalence is with regard to which inputs will match, but:
- *not* with regard to which actions will be invoked while matching.

## Combinators

These rules are in namespace `::pegtl`.

Combinators (or combinator rules) are rules that combine (other) rules into new ones.

###### `at< R, ... >`

* Succeeds if and only if `seq< R, ... >` would succeed.
* Consumes nothing, i.e. rewinds after matching.
* Disables all actions.

###### `at_try_catch< R, ... >`

* Equivalent to `at< try_catch< R, ... > >`.

###### `at_try_catch_type< E, R, ... >`

* Equivalent to `at< try_catch_type< E, R, ... > >`.

###### `control< C, R, ... >`

* Equivalent to `seq< R, ... >`, but:
* Uses the given control class template `C` for raising errors and debug hooks.

###### `disable< R, ... >`

* Equivalent to `seq< R, ... >`, but:
* Disables all actions.

###### `enable< A, R, ... >`

* Equivalent to `seq< R, ... >`, but:
* Uses the given action class template `A` for actions.

###### `if_must< R, S, ... >`

* Attempts to match `R` and depending on the result proceeds with either `must< S, ... >` or `failure`.
* Equivalent to `seq< R, must< S, ... > >`.
* Equivalent to `if_then_else< R, must< S, ... >, failure >`.

###### `if_must_else< R, S, T >`

* Attempts to match `R` and depending on the result proceeds with either `must< S >` or `must< T >`.
* Equivalent to `if_then_else< R, must< S >, must< T > >`.

###### `if_then_else< R, S, T >`

* Equivalent to `sor< seq< R, S >, seq< not_at< R >, T > >`.

###### `list< R, S >`

* Matches a non-empty list of `R` separated by `S`.
* Equivalent to `seq< R, star< S , R > >`.

###### `list< R, S, P >`

* Matches a non-empty list of `R` separated by `S` where each `S` can be padded by `P`.
* Equivalent to `seq< R, star< pad< S, P >, R > >`.

###### `list_must< R, S >`

* Matches a non-empty list of `R` separated by `S`.
* Similar to `list< R, S >`, but if there is an `S` it **must** be followed by an `R`.
* Equivalent to `seq< R, star< if_must< S, R > > >`.

###### `list_must< R, S, P >`

* Matches a non-empty list of `R` separated by `S` where each `S` can be padded by `P`.
* Similar to `list< R, S, P >`, but if there is an `S` it **must** be followed by an `R`.
* Equivalent to `seq< R, star< if_must< pad< S, P >, R > > >`.

###### `list_tail< R, S >`

* Matches a non-empty list of `R` separated by `S` with optional trailing `S`.
* Equivalent to `seq< list< R, S >, opt< S > >`.

###### `list_tail< R, S, P >`

* Matches a non-empty list of `R` separated by `S` with optional trailing `S` and padding `P` inside the list.
* Equivalent to `seq< list< R, S, P >, opt< star< P >, S > >`.

###### `must< R, ... >`

* Equivalent to `seq< R, ... >`, but:
* Converts local failure into global failure.

###### `not_at< R, ... >`

* Succeeds if and only if `seq< R, ... >` would **not** succeed.
* Consumes nothing, i.e. rewinds after matching.
* Disables all actions.

###### `opt< R, ... >`

* Optional `seq< R, ... >`, i.e. attempt to match `seq< R, ... >` and signal success regardless of the result.
* Equivalent to `sor< seq< R, ... >, success >`.

###### `pad< R, S, T = S >`

* Matches an `R` that can be padded by arbitrary many `S` on the left and `T` on the right.
* Equivalent to `seq< star< S >, R, star< T > >`.

###### `pad_opt< R, P >`

* Matches an optional `R` that can be padded by arbitrary many `P` or just arbitrary many `P`.
* Equivalent to `seq< star< P >, opt< R, star< P > > >`.

###### `plus< R, ... >`

* Matches `seq< R, ... >` as often as possible and succeeds if it matches at least once.
* Equivalent to `rep_min< 1, R, ... >`.

###### `rep< Num, R, ... >`

* Matches `seq< R, ... >` for `Num` times without checking for further matches.
* Equivalent to `seq< seq< R, ... >, ..., seq< R, ... > >` where `seq< R, ... >` is repeated `Num` times.

###### `rep_max< Max, R, ... >`

* Matches `seq< R, ... >` for at most `Max` times and verifies that it doesn't match more often.
* Equivalent to `rep_min_max< 0, Max, R, ... >`.

###### `rep_min< Min, R, ... >`

* Matches `seq< R, ... >` as often as possible and succeeds if it matches at least `Min` times.
* Equivalent to `seq< rep< Min, R, ... >, star< R, ... > >`.

###### `rep_min_max< Min, Max, R, ... >`

* Matches `seq< R, ... >` for `Min` to `Max` times and verifies that it doesn't match more often.
* Equivalent to `seq< rep< Min, R, ... >, rep_opt< Max - Min, R, ... >, not_at< R, ... > >`.

###### `rep_opt< Num, R, ... >`

* Matches `seq< R, ... >` for zero to `Num` times without check for further matches.
* Equivalent to `rep< Num, opt< R, ... > >`.

###### `seq< R, ... >`

* Sequence or *conjunction* of rules.
* Matches the given rules `R, ...` in the given order.
* Fails and stops matching when one of the given rules fails.
* Consumes everything that the rules `R, ...` consumed.

###### `sor< R, ... >`

* Choice or *disjunction* of rules.
* Matches the given rules `R, ...` in the given order.
* Succeeds and stops matching when one of the given rules succeeds.
* Consumes whatever the first rule that succeeded consumed.

###### `star< R, ... >`

* Matches `seq< R, ... >` as often as possible and always succeeds.

###### `star_must< R, S, ... >`

* Equivalent to `star< if_must< R, S, ... > >`.

###### `try_catch< R, ... >`

* Equivalent to `seq< R, ... >`, but:
* Converts global failure (exception) into local failure (return value `false`).
* Catches exceptions of type `pegtl::parse_error`.

###### `try_catch_type< E, R, ... >`

* Equivalent to `seq< R, ... >`, but:
* Converts global failure (exception) into local failure (return value `false`).
* Catches exceptions of type `E`.

###### `until< R >`

* Consumes all input until `R` matches.
* Equivalent to `until< R, any >`.

###### `until< R, S, ... >`

* Matches `seq< S, ... >` as long as `at< R >` does not match and succeeds when `R` matches.
* Equivalent to `seq< star< not_at< R >, not_at< eof >, S, ... >, R >`.

## Basic Rules

These rules are in namespace `::pegtl`.

###### `bytes< Num >`

* Succeeds when the input contains at least `Num` further bytes.
* Consumes these `Num` bytes from the input.

###### `eof`

* Succeeds at "end-of-file", i.e. when the input is empty or all input has been consumed.
* Does not consume input.

###### `failure`

* Dummy rule that never succeeds.
* Does not consume input.

###### `success`

* Dummy rule that always succeeds.
* Does not consume input.

## ASCII Rules

These rules are in the inline namespace `::pegtl::ascii`.

The ASCII rules operate on single bytes, without restricting the range of values to 7 bits.
They are compatible with input with the 8th bit set in the sense that nothing breaks in their presence.
Rules like `ascii::any` or `ascii::not_one< 'a' >` will match all possible byte values,
and all possible byte values excluding `'a'`, respectively. However the character class rules like
`ascii::alpha` only match the corresponding ASCII characters.

(It is possible to match UTF-8 multi-byte characters with the ASCII rules, for example the Euro sign code point `U+20AC`, which is encoded by the UTF-8 sequence `E2 82 AC`, can be matched by either `pegtl::ascii::string< 0xe2, 0x82, 0xac >` or `pegtl::utf8::one< 0x20ac >`.)

###### `alnum`

* Matches and consumes a single ASCII alphabetic or numeric character.
* Equivalent to `ranges< 'a', 'z', 'A', 'Z', '0', '9' >`.

###### `alpha`

* Matches and consumes a single ASCII alphabetic character.
* Equivalent to `ranges< 'a', 'z', 'A', 'Z' >`.

###### `any`

* Matches and consumes any single byte, including all ASCII characters.
* Equivalent to `bytes< 1 >`.

###### `at_not_one< C, ... >`

* Succeeds when the next input byte is **not** one of `C, ...`.
* Does not consume input.
* Equivalent to `at< not_one< C, ... > >`.

###### `at_not_range< C, D >`

* Succeeds when the next input byte is **not** in the closed range `C ... D`.
* Does not consume input.
* Equivalent to `at< not_range< C, D > >`.

###### `at_one< C, ... >`

* Succeeds when the next input byte is one of `C, ...`.
* Does not consume input.
* Equivalent to `at< one< C, ... > >`.

###### `at_range< C, D >`

* Succeeds when the next input byte is in the closed range `C ... D`.
* Does not consume input.
* Equivalent to `at< range< C, D > >`.

###### `blank`

* Matches and consumes a single ASCII horizontal space or horizontal tabulator character.
* Equivalent to `one< ' ', '\t' >`.

###### `digit`

* Matches and consumes a single ASCII decimal digit character.
* Equivalent to `range< '0', '9' >`.

###### `eol`

* Matches and consumes a single ASCII line-feed character.
* Equivalent to `one< '\n' >`.

###### `eolf`

* Matches and consumes a single ASCII line-feed character **or** succeeds at end-of-file.
* Equivalent to `sor< eol, eof >`.

###### `identifier_first`

* Matches and consumes a single ASCII character permissible as first character of a C identifier.
* Equivalent to `ranges< 'a', 'z', 'A', 'Z', '_' >`.

###### `identifier_other`

* Matches and consumes a single ASCII character permissible as subsequent character of a C identifier.
* Equivalent to `ranges< 'a', 'z', 'A', 'Z', '0', '9', '_' >`.

###### `identifier`

* Matches and consumes an ASCII identifier as defined for the C programming language.
* Equivalent to `seq< identifier_first, star< identifier_other > >`.

###### `istring< C, D, ... >`

* Matches and consumes the given ASCII string `C, D, ...` with case insensitive matching.
* Similar to `string< C, D, ... >`, but:
* For ASCII letters a-z and A-Z the match is case insensitive.

###### `lower`

* Matches and consumes a single ASCII lower-case alphabetic character.
* Equivalent to `range< 'a', 'z' >`.

###### `not_one< C, ... >`

* Succeeds when the input is not empty, and:
* The next input byte is **not** one of `C, ...`.
* Consumes one byte when it succeeds.

###### `not_range< C, D >`

* Succeeds when the input is not empty, and:
* The next input byte is **not** in the closed range `C ... D`.
* Consumes one byte when it succeeds.

###### `nul`

* Matches and consumes an ASCII nul character.
* Equivalent to `one< 0 >`.

###### `one< C, ... >`

* Succeeds when the input is not empty, and:
* The next input byte is one of `C, ...`.
* Consumes one byte when it succeeds.

###### `print`

* Matches and consumes any single ASCII character traditionally defined as printable.
* Equivalent to `range< 32, 126 >`.

###### `range< C, D >`

* Succeeds when the input is not empty, and:
* The next input byte is in the closed range `C ... D`.
* Consumes one byte when it succeeds.

###### `ranges< C1, D1, C2, D2, ... >`

* Equivalent to `sor< range< C1, D1 >, range< C2, D2 >, ... >`.

###### `ranges< C1, D1, C2, D2, ..., E >`

* Equivalent to `sor< range< C1, D1 >, range< C2, D2 >, ..., one< E > >`.

###### `seven`

* Matches and consumes any single true ASCII character that fits into 7 bits.
* Equivalent to `range< 0, 127 >`.

###### `shebang`

* Equivalent to `seq< string< '#', '!' >, until< eolf > >`.

###### `space`

* Matches and consumes a single space, line-feed, carriage-return, horizontal-tab, vertical-tab or form-feed.
* Equivalent to `one< ' ', '\n', '\r', 't', '\v', '\f' >`.

###### `string< C, D, ... >`

* Matches and consumes a string, a sequence of bytes or single-byte characters.
* Equivalent to `seq< one< C >, one< D >, ... >`.

###### `upper`

* Matches and consumes a single ASCII upper-case alphabetic character.
* Equivalent to `range< 'A', 'Z' >`.

###### `xdigit`

* Matches and consumes a single ASCII hexadecimal digit character.
* Equivalent to `ranges< '0', '9', 'a', 'f', 'A', 'F' >`.

## UTF-8 Rules

These rules are in namespace `::pegtl::utf8`.

The same rules are implemented for UTF-8 as are for UCS-4.

A unicode code point is considered *valid* when it is in the range `0` to `0x10ffff`.

###### `any`

* Succeeds when the input is not empty, and:
* The next 1-4 bytes are the UTF-8 encoding of a valid unicode code point.
* Consumes the 1-4 bytes when it succeeds.

###### `at_not_one< C, ... >`

* Equivalent to `at< not_one< C, ... > >`.

###### `at_not_range< C, D >`

* Equivalent to `at< not_range< C, D > >`.

###### `at_one< C, ... >`

* Equivalent to `at< one< C, ... > >`.

###### `at_range< C, D >`

* Equivalent to `at< range< C, D > >`.

###### `not_one< C, ... >`

* Succeeds when the input is not empty, and:
* The next 1-4 bytes are the UTF-8 encoding of a valid unicode code point, and:
* The input code point is **not** one of the given code points `C, ...`.
* Consumes the 1-4 bytes when it succeeds.

###### `not_range< C, D >`

* Succeeds when the input is not empty, and:
* The next 1-4 bytes are the UTF-8 encoding of a valid unicode code point, and:
* The input code point `B` satisfies `B < C || D < B`.
* Consumes the 1-4 bytes when it succeeds.

###### `one< C, ... >`

* Succeeds when the input is not empty, and:
* The next 1-4 bytes are the UTF-8 encoding of a valid unicode code point, and:
* The input code point is one of the given code points `C, ...`.
* Consumes the 1-4 bytes when it succeeds.

###### `range< C, D >`

* Succeeds when the input is not empty, and:
* The next 1-4 bytes are the UTF-8 encoding of a valid unicode code point, and:
* The input code point `B` satisfies `C <= B && B <= D`.
* Consumes the 1-4 bytes when it succeeds.

###### `ranges< C1, D1, C2, D2, ... >`

* Equivalent to `sor< range< C1, D1 >, range< C2, D2 >, ... >`.

###### `ranges< C1, D1, C2, D2, ..., E >`

* Equivalent to `sor< range< C1, D1 >, range< C2, D2 >, ..., one< E > >`.

## UCS-4 Rules

These rules are in namespace `::pegtl::ucs4`.

The same rules are implemented for UCS-4 as are for UTF-8.

UCS-4 support should be considered a proof-of-concept.
Some low-level issues still need to be sorted out:

- Only host byte order is currently supported.
- An unaligned input will lead to unaligned memory accesses.

Unaligned memory is no problem on x86 compatible processors;
on some other architectures unaligned accesses crash the application with a `bus error`.

###### `any`

* Succeeds when the input contains at least 4 bytes, and:
* The 4 input bytes encode a valid unicode code point.
* Consumes these 4 bytes when it succeeds.

###### `at_not_one< C, ... >`

* Equivalent to `at< not_one< C, ... > >`.

###### `at_not_range< C, D >`

* Equivalent to `at< not_range< C, D > >`.

###### `at_one< C, ... >`

* Equivalent to `at< one< C, ... > >`.

###### `at_range< C, D >`

* Equivalent to `at< range< C, D > >`.

###### `not_one< C, ... >`

* Succeeds when the input contains at least 4 bytes, and:
* The 4 input bytes encode a valid unicode code point, and:
* The input code point is **not** one of the given code points `C, ...`.
* Consumes the 4 bytes when it succeeds.

###### `not_range< C, D >`

* Succeeds when the input contains at least 4 bytes, and:
* The 4 input bytes encode a valid unicode code point, and:
* The input code point `B` satisfies `B < C || D < B`.
* Consumes the 4 bytes when it succeeds.

###### `one< C, ... >`

* Succeeds when the input contains at least 4 bytes, and:
* The 4 input bytes encode a valid unicode code point, and:
* The input code point is one of the given code points `C, ...`.
* Consumes the 4 bytes when it succeeds.

###### `range< C, D >`

* Succeeds when the input contains at least 4 bytes, and:
* The 4 input bytes encode a valid unicode code point, and:
* The input code point `B` satisfies `C <= B && B <= D`.
* Consumes the 4 bytes when it succeeds.

###### `ranges< C1, D1, C2, D2, ... >`

* Equivalent to `sor< range< C1, D1 >, range< C2, D2 >, ... >`.

###### `ranges< C1, D1, C2, D2, ..., E >`

* Equivalent to `sor< range< C1, D1 >, range< C2, D2 >, ..., one< E > >`.