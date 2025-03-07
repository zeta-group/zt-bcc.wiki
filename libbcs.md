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

# Configuration macros
The following macros must be defined before including libbcs to have any effect.
## `LIBBCS_ARR_EXTRA`
Changes the additional amount of items to allocate for dynamic arrays. Default is `1`.
## `HEAP_SIZE`
If `#pragma pointer_space` has not been used yet or set to `module`, this controls the size of the module array allocated for the heap. Default is `65536`.