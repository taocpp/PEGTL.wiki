The following grammars are included with the PEGTL.

Grammar                                       | Description                                                                                     | Status
----------------------------------------------| ------------------------------------------------------------------------------------------------| --------------------------------
`pegtl/contrib/abnf.hh`                       | Core ABNF rules according to RFC 5234.                                                          | Stable
`pegtl/contrib/http.hh`                       | HTTP 1.1 grammar according to RFC 7230.                                                         | Experimental
`pegtl/contrib/json.hh`                       | JSON grammar according to RFC 4627 (for UTF-8 encoded JSON only).                               | Stable
`pegtl/contrib/uri.hh`                        | URI grammar according to RFC 3986.                                                              | Experimental

Feedback regarding these grammars is highly welcome, in particular whether there are grammar sub-rules that need to be defined as separate classes in order to provide additional anchor rules to which actions can be attached.

Similarly, if you have written a grammar with the PEGTL that might be generally useful, you are highly welcome to contribute it for inclusion in future versions. Please contact us at **pegtl (at) colin-hirsch.net**.