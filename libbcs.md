All libbcs functions are under the `bcs` namespace.

# Memory allocation functions
libbcs provides the C family of memory allocation functions.
## `void[]* malloc (int size)`
Allocates a block of memory of the specified size and returns a pointer to it.
## `void free (void[]* ptr)`
Frees the block of memory previously allocated by malloc, pointed at by `ptr`.
## `void[]* realloc (void[]* ptr, int size)`
Resizes the block of memory previously allocated by malloc to the specified size. Like POSIX `realloc`, it will act as a call to `free` if the pointer is not `null` and size is zero, and return a pointer to a new block of memory if ptr is `null` and size is non-zero.

On success, returns a pointer to the newly allocated block of memory. The passed-in pointer is invalidated and should not be accessed.
On failure, returns `null`, in which case the passed-in pointer is still valid and may need to be freed with `free`.
## `void[]* alloca (int size)`
Unlike the death trap that is the non-standard `alloca` function in C, `alloca` simply creates an allocation that is automatically freed after one tic. It otherwise behaves identically to `malloc`.