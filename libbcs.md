All libbcs functions are under the `bcs` namespace.
Some text in this page is taken from [cppreference.com](https://en.cppreference.com)

# Memory allocation functions
libbcs provides the C family of memory allocation functions.
## `void[]* malloc (int size)`
Allocates an uninitialized block of memory of the specified size and returns a pointer to it.

On success, returns the pointer to the beginning of newly allocated memory. To avoid a memory leak, the returned pointer must be deallocated with `free` or `realloc`.
On failure, returns `null`.

Since the block of memory is completely uninitialized, make sure you initialize it yourself. There may be random garbage data from previous allocations in there.

## `void free (void[]* ptr)`
Frees the block of memory previously allocated by malloc, pointed at by `ptr`. If `ptr` is `null`, nothing happens.
## `void[]* realloc (void[]* ptr, int size)`
Resizes the block of memory previously allocated by malloc to the specified size. Like POSIX `realloc`, it will act as a call to `free` if the pointer is not `null` and size is zero, and return a pointer to a new block of memory if ptr is `null` and size is non-zero.

On success, returns a pointer to the newly allocated block of memory. The passed-in pointer is invalidated and should not be accessed.
On failure, returns `null`, in which case the passed-in pointer is still valid and may need to be freed with `free`.
## `void[]* alloca (int size)`
Unlike the death trap that is the non-standard `alloca` function in C, `alloca` simply creates an allocation that is automatically freed after one tic. It otherwise behaves identically to `malloc`.

# Dynamic array functions
libbcs provides a set of functions to use array reference types for dynamic arrays.
## `void[]? arrNew (int len, int elementSize = 1)`
Creates a new dynamic array of length `len`. `elementSize` determines the size of each element, useful for arrays of larger types, like structures. Like memory allocated by `malloc`, the array is not initialized.

Returns `null` on failure.
## `void arrDelete (void[]? arr)`
Frees the memory used by the dynamic array `arr`. **This MUST be used for freeing dynamic arrays! `free` won't work!**
## `void[]? arrResize (void[]? arr, int size, int elementSize = 1)`
Resizes the existing dynamic array `arr` to the specified `size`, with the specified `elementSize`. As with `realloc`, the returned reference may be `null` on failure.

# printf-style functions
Wrappers for most ZDACS printing functions are available. Only the basic syntax without flags or modifiers is available.
* `printf`
* `printboldf`
* `logf`
* `strformat` - `StrParam` wrapper

The following conversion format specifiers are available:
* `%i`/`%d` - prints a decimal number/integer
* `%c` - prints a character
* `%f` - prints a fixed point number. Prints more accurately than the native cast type
* `%s` - prints a string
* `%n` - equivalent to `n:` cast type in ACS `Print`
* `%x` - prints a number in hexadecimal
* `%b` - prints a number in binary
* `%k` - equivalent to `k:` cast type in ACS `Print`
* `%l` - equivalent to `l:` cast type in ACS `Print`

# Miscellaneous functions
## `void memmove (void[]* dst, void[]* src, int size)`
Copies `size` words from the space pointed to by `src` to the space pointed to by `dst`. Like C `memmove`, this handles overlapping regions.

`memcpy` is a type safe compiler intrinsic in BCS and as such is not provided in libbcs.

## `void memcmp (void[]* a, void[]* b, int size)`
Compares the first `size` words from the spaces pointed to by `a` and `b` with each other. The sign of the result is the sign of the difference between the values of the first pair of bytes (both interpreted as `int`s) that differ in the objects being compared. 

# Map template
libbcs provides a template for associative arrays/maps/dictionaries. This "template" is implemented using macros to generate the necessary specialized code for each type.
## `LIBBCS_T_MAP_DECL(name, keyType, valType)`
Forward declares the map type, iterator type and all functions related to them. Use in headers to expose your map type to other libraries.
`name` is the name of the resulting type. Declares both a `struct name` type, and a `nameT` alias to it. `keyType` is the type of the keys, and `valType` is the type of the values.

## `LIBBCS_T_MAP_DEFN(name, keyType, valType, cmpfunc)`
Defines the map type, iterator type and all functions related to them. This makes the map actually usable.

`cmpfunc` is a comparison function to be used for keys, and must be one of:
* `LIBBCS_SIMPLE_CMP` - for most single-word types except strings
* `LIBBCS_STRING_CMP` - for strings, uses ACS `StrCmp`

## Generated functions for the map type
### `struct name* name_New ()`
Creates a map of the appropriate type.

### `void name_Delete (struct name* ptr)`
Frees the memory used by the map pointed to by `ptr`.

### `valType name_Get (struct name* ptr, keyType key)`
Returns the value on `key`, on the map pointed to by `ptr`. Returns `0` on failure.

### `void name_Put (struct name* ptr, keyType key, valType val)`
Inserts (or updates) the value on `key` with `val` on the map pointed to by `ptr`.

### `void name_Remove (struct name* ptr, keyType key)`
Removes the `key` from the map pointed to by `ptr`.

### `bool name_Check (struct name* ptr, keyType key)`
Returns `true` if the `key` exists in the map pointed to by `ptr`. `false` if it does not.

## Generated functions for the map iterator type
### `struct nameIterator* nameIterator_New (struct name* map)`
Creates an iterator for the `map` passed in.

### `struct nameIterator* nameIterator_Delete (struct nameIterator* ptr)`
Frees the memory used by the map iterator pointed to by `ptr`.

### `bool nameIterator_Next (struct nameIterator* ptr)`
Returns `false` when there's no more entries in the map being iterated, and `true` otherwise. While it returns `true`, use the next two functions to get the appropriate info.

Once there's no more entries in the map, this function will automatically call `nameIterator_Delete` on the iterator.

### `keyType nameIterator_GetKey (struct nameIterator* ptr)`
Returns the key for the current entry. Do not call before calling `Next` or if `Next` returned `false`.

### `valType nameIterator_GetVal (struct nameIterator* ptr)`
Returns the value for the current entry. Do not call before calling `Next` or if `Next` returned `false`.

# Configuration macros
The following macros must be defined before including libbcs to have any effect.
## `LIBBCS_ARR_EXTRA`
Changes the additional amount of items to allocate for dynamic arrays. Default is `1`.
## `HEAP_SIZE`
If `#pragma pointer_space` has not been used yet or set to `module`, this controls the size of the module array allocated for the heap. Default is `65536`.