## Prerequisites

The PEGTL makes extensive use of some C++11 features.
It was tested out-of-the-box with:

* GCC 4.8
* Clang 3.5
* Visual Studio 2015

on

* Linux
* Mac OS X
* Windows

It requires the `--std=c++11` compiler switch and is compatible with all newer versions of GCC and reasonably recent versions of Clang.
It might also work with other compilers with good C++11 support on any sufficiently compatible platform.

The PEGTL is written with an emphasis on clean code and is compatible with the `-pedantic`, `-Wall`, `-Wextra` and `-Werror` compiler switches, which are also used by the included `Makefile` by default.

## Compilation

Since the PEGTL is a header-only library, _it doesn't itself need to be compiled_.
In terms of installation for use in other projects, the following steps are required.

- The `pegtl/` directory and `pegtl.hh` header should be copied somewhere, e.g.

  - to `/usr/local/include/` in order to use it system-wide, or
  - to some appropriate directory within your project.

- A compatible compiler with appropriate compiler switches must be used.
- The compiler search-path for include files must include (no pun intended) the directory that contains the `pegtl/` directory and `pegtl.hh` header.

The `Makefile` and `.cc`-files included in the PEGTL distribution archive serve as practical examples on how to develop grammars and applications with the PEGTL.
Invoking `make` in the main PEGTL directory builds all included example programs and builds and runs all unit tests.

## Limitations

The `Makefile` is as simple as possible, but should manage to build the examples and unit tests on Linux with GCC and on Mac OS X with Clang (as supplied by Apple).
When running into problems using other combinations, please consult the `Makefile` for customising the build process.

The following limitations exist when **not** compiling with GCC or Clang.

- The demangling of class names for error messages is not performed (the mangled name is used instead).

- The `::mmap(2)`-based file reader is not included (but the `std::fread(3)`-based reader is).

## Hello, world!

Since the PEGTL is a parser library, here is an "inverse hello world" example that parses,
rather than prints, the string `Hello, foo!` for any sequence of alphabetic ASCII characters `foo`.

```c++
// Copyright (c) 2014-2015 Dr. Colin Hirsch and Daniel Frey
// Please see LICENSE for license or visit https://github.com/ColinH/PEGTL/

#include <string>
#include <iostream>

#include <pegtl.hh>

namespace hello
{
   struct prefix : pegtl::string< 'H', 'e', 'l', 'l', 'o', ',', ' ' > {};
   struct name : pegtl::plus< pegtl::alpha > {};
   struct grammar : pegtl::seq< prefix,
                                name,
                                pegtl::one< '!' >,
                                pegtl::eof > {};

   template< typename Rule >
   struct action
      : pegtl::nothing< Rule > {};

   template<> struct action< name >
   {
      static void apply( const pegtl::input & in,
                         std::string & name )
      {
         name = in.string();
      }
   };
}

int main( int argc, char * argv[] )
{
   if ( argc > 1 ) {
      std::string name;
      pegtl::parse< hello::grammar, hello::action >( 1,
                                                     argv,
                                                     name );
      std::cout << "Good bye, " << name << "!" << std::endl;
   }
}
```

Assuming you are in the main directory of the PEGTL,
the above source can be found in the `examples/` directory.
Compile the program with something like

```sh
$ g++ --std=c++11 -I. examples/hello_world.cc -o hello_world
```

and then invoke it as follows:

```sh
$ ./hello_world 'Hello, world!'
Good bye, world!
$ ./hello_world 'Hello, Colin!'
Good bye, Colin!
$ ./hello_world 'Hallo, Paula!'
terminate called after throwing an instance of 'pegtl::parse_error'
  what():  pegtl: parse error matching rule hello::prefix reading 'argv[ 1 ]' number 1 offset 0
Aborted (core dumped)
```

Frequently an application will include a top-level `try-catch` block to handle the exception.