## Changelog

#### 1.1.0

*Not yet released*

* Improved Unicode support, especially for UTF-16 and surrogate pairs.
* A [state](Rule-Reference#state-s-r-)'s `S::success()`-method can now have an extended signature to get access to the current `apply_mode`, *action*- and *control* class (template).
* The `contrib/raw_string` class template now calls `Action<raw_string<...>::content>::apply()` with the user's state(s).

#### 1.0.0

Released on 2015-03-29

* First release.

#### Previous

The changelog of the old 0.x versions was dropped due to the [large refactoring](2014-Refactoring) preceding version 1.0.0.

The PEGTL was initially developed in 2008 as an experiment in C++0x based on ideas from the YARD library by Christopher Diggins.
Several years of real-world experience and smaller updates passed until 2014, when some of the more experimental PEGTL features were removed, the remaining parts refactored and refined, and some interesting additions made.
