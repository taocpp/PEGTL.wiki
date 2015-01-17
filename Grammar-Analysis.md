The PEGTL contains an `analyze()`-function that checks a grammar for rules that can go into an infinite loop without consuming input.

Unfortunately, given the expressive power of PEGs and the possibility of arbitrary custom combinator rules, it is impossible to detect *all* kinds of infinite loops.

## Rule Analysis

In order to run an analysis on a grammar it is necessary to explicitly include `pegtl/analyze.hh`.
Then call `pegtl::analyze()` with the top-level grammar rule as template argument.

```c++
#include <pegtl/analyze.hh>

const size_t issues_found = pegtl::analyze< my_grammar >();
```

The `analyze()`-function returns the number of issues found and writes some information about them to `std::cout`.

Analysing a grammar is usually only done while developing and debugging a grammar, or after every change to the rules.

Regarding the kinds of issues that are detected, consider the following example grammar rules.

```c++
struct bar;

struct foo
   : sor< digit, bar > {};

struct bar
   : plus< foo > {};
```

When attempting to match `bar` against an input where the next character is not a digit the parser immediately goes into an infinite loop between `bar` calling `foo` and then `foo` calling `bar` again.

Due to the differences regarding backtracking and non-deterministic behaviour, this kind of infinite loop is a frequent issue when translating a CFG into a PEG.

## Background

In order to look for infinte loops in a grammar, the `analyze()`-function needs to know something about all the rules in the grammar.
This "something" consists of a classification of the rules according to the following enum, plus, for non-atomic rules, a type list with all the sub-rules.

```c++
enum class rule_type : char
{
   CONJUNCTION,
   DISJUNCTION,

   CAN_SUCCEED_WITHOUT_CONSUME,
   ALWAYS_CONSUMES_WHEN_SUCCEEDS,

   RULE_UNTIL,
   RULE_IF_THEN_ELSE,
   RULE_IF_MUST_ELSE
};
```

The process to provide the enum value and the type list to the `analyze()`-function has two stages.

1. The rules must contain an `internal_t` type member that is the type of a parser rule.
2. There must be an overload of `pegtl::analysis::insert_rule()` for the type `internal_t`.

All rules that are part of a grammar that is to be analysed with `analyze()` need an `internal_t` member type,
however the `internal_t` member type of a rule class X is often for a *different* rule class Y of equal parsing semantics!

(For example rules like `one` and `ranges` behave just like `any` regarding their behaviour of never succeeding without consuming input, therefore all three classes have the same `internal_t` of `any`; similarly rules like `control` and `action` behave just like `seq` and have a corresponding `internal_t`.)

For all rule classes that are used for an `internal_t`, an appropriate `insert_rule()`-overload must exist and make an appropriate entry into a data structure that describes the grammar in the simplified way explained at the beginning of this section, including all sub-rules, if any.

## Custom Rules

For many custom rules it will be sufficient to let them pose as different rule via their `internal_t` member type.

All custom rules that are guaranteed to consume input when returning `true` from their `match()`-functions can use the `internal_t` from `pegtl::ascii::any`, without the need to implement a dedicated `pegtl::analysis::insert_rule()` overload.

For all other rules, it should first be checked whether any other rule in the PEGTL has an equal behaviour regarding the properties that are relevant to the `analyze()`-function.
If such a rule exists, it can be used for `internal_t`.

Otherwise the rule itself should be used for `internal_t`, and a custom `insert_rule()`-overload must be implemented, too.
In this not very frequent case, the implementations of `insert_rule()` contained in the PEGTL should be studied to understand how to proceed.
If the rule goes beyond what is currently possible or other questions remain, please contact the authors at **pegtl (at) colin-hirsch.net**.
