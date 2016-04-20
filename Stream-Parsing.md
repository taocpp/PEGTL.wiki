The core of the PEGTL is optimised for parsing single contiguous blocks of memory, e.g. `mmap(2)ed` files or `std::string`s.

In cases where the input does not fit into memory, or there are other reasons to not buffer *everything* before starting a parsing run, it is possible, with a little help from the grammar, to perform a kind of *incremental* parsing.

## Grammar and Buffering

A buffer is used to keep a portion of the input data in contiguous memory.
The buffer is allocated at the begin of the parsing run with a user-supplied maximum size.

This maximum size must be chosen depending on the grammar and on the actions, and ensure that, in practice, it can hold enough data to invoke all actions, and to perform expected backtracking.

The buffer is automatically filled by the parsing rules that require input data, however **discarding data from the buffer is** (currently) **not automatic**:
The grammar has to call the [`discard`](Rule-Reference#discard) and [`discard_if<>`](Rule-Reference#discard_if-r-) in appropriate places.

## Other Data Sources

The PEGTL contains a set of stream parser functions that take care of everything (except discarding data from the buffer, see above) for certain data sources.
In order to support other data sources, it is necessary to create a custom input class, usually by creating a suitable *reader* class that can be supplied as template argument to class `pegtl::buffer_input`.

The reader class can be anything, including a `std::function`, that can be called (to be continued...)

...