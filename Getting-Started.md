Prerequisites
=============

The PEGTL makes extensive use of some C++11 features.
It has been tested with the following compilers:

- G++ 4.8 or later with ``--std=c++11``.
- Clang 3.2 or later with ``--std=c++11``.

The PEGTL is written with an emphasis on clean code and is compatible with the ``-pedantic``, ``-Wall``, ``-Wextra`` and ``-Werror`` compiler switches found in these compilers.

Since the PEGTL is a header-only library not much needs to be done in terms of installation:

- The ``pegtl`` directory and ``pegtl.hh`` header should be copied somewhere, e.g.

  - to ``/usr/local/include`` in order to use it system-wide, or
  - to some appropriate directory within your project.

- A compatible compiler with appropriate compiler switches must be used.
- The compiler search-path for include files must include (no pun intended) the directory that contains the ``pegtl`` directory and ``pegtl.hh`` header.

The ``Makefile`` and ``.cc``-files included in the PEGTL distribution archive serve as practical examples on how to develop grammars and applications with the PEGTL.

Hello, world!
=============

Since the PEGTL is a parser library, here is an "inverse hello world" example that parses,
rather than prints, the string "Hello, *foo*!" for any sequence of alphabetic ASCII characters "*foo*".

.. code:: c++

   // Copyright (c) 2014-2015 Dr. Colin Hirsch and Daniel Frey
   // Please see LICENSE for license or visit https://github.com/ColinH/PEGTL/

   #include <string>
   #include <iostream>

   #include <pegtl.hh>

   namespace hello
   {
     struct prefix : pegtl::string< 'H', 'e', 'l', 'l', 'o', ',', ' ' > {};
     struct name : pegtl::plus< pegtl::alpha > {};
     struct grammar : pegtl::seq< prefix, name, pegtl::one< '!' >, pegtl::eof > {};

     template< typename Rule >
     struct action
        : pegtl::nothing< Rule > {};

     template<> struct action< name >
     {
       static void apply( const pegtl::input & in, std::string & name )
       {
         name = in.string();
       }
     };
   }

   int main( int argc, char * argv[] )
   {
     if ( argc > 1 ) {
       std::string name;
       pegtl::parse< hello::grammar, hello::action >( argv[ 1 ], "argv[ 1 ]", name );
       std::cout << "Good bye, " << name << "!" << std::endl;
     }
   }

Assuming you are in the main directly of the PEGTL, the above source can be found
in the ``source/`` directory. Compile the program and start it like this:

.. code::

   $ g++ --std=c++11 -I. source/hello_world.cc -o hello_world
   $ ./hello_world "Hello, world!"
   Good bye, world!
   $ ./hello_world "Hello, Colin!"
   Good bye, Colin!
   $ ./hello_world "Hallo, Paula!"
   terminate called after throwing an instance of 'pegtl::parse_error'
     what():  pegtl: parse error matching rule hello::prefix reading 'argv[ 1 ]' number 1 offset 0
   Aborted (core dumped)
