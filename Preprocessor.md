
The BCS preprocessor attempts to replicate much of the behavior of the C (C99) preprocessor. The preprocessor is case-insensitive. To be compatible with ACS, the preprocessor-based `#define` and `#include` directives only get executed if they appear in an `#if/#ifdef/#ifndef` block:

```
#if 1
   #define MAKE_STR( arg ) #arg
#endif

script MAKE_STR( 1 2 3 ) enter {
   Print( s: MAKE_STR( Hello World! ) );
}
```

Alternatively, the pragmas `#pragma raw include/define on/off` can be used to toggle preprocessor `#include` and/or `#define`, respectively, from that point in the file onward.

```
#pragma raw define on

#define MAKE_STR( arg ) #arg

script MAKE_STR( 1 2 3 ) enter {
   Print( s: MAKE_STR( Hello World! ) );
}
```
The main difference from regular ACS `#include` is that preprocessor include may appear almost anywhere in the file, as long as it is at the start of a line, whereas the ACS directive may only occur at global scope. That means that this is possible when using preprocessor `#include`, but not with the ACS version:
```
#pragma raw include on

script "Include_Test" enter
{
   #include "acscode.txt"
}
```

<h4>String literal concatenation</h4>

The compiler performs _string literal concatenation_: adjacent string literals are combined to form a single string literal. This can be used to break up a long string literal into smaller parts, making it easier to see the whole string:

```
script "Main" enter {
   Print( s:
      "This is a very long string. It will require a lot of horizontal "
      "scrolling to see it all. Horizontal scrolling is not fun. Thankfully, "
      "we can break this string into smaller strings, which will then be "
      "combined into a single string by the compiler. Awesome!" );
}
```

<h4>Line concatenation</h4>

A line of code can be broken up into multiple lines. To break up a line, position your cursor somewhere on the line, type in a backslash character, then press Enter. Make sure no other characters follow the backslash, not even whitespace characters like tabs and spaces.

```
script "Main" enter {
   str reallyniceintro = "Hello, World!";
   Print( s: really\
nice\
intro );
}
```

Line concatenation is useful for breaking up a long macro into multiple shorter lines:

```
#if 1

// Macro on one line.
#define LOOP( code, times ) for ( int i = 0; i < ( times ); ++i ) { code; }

// The same macro, but spread over multiple lines.
#define LOOP( code, times ) \
   for ( int i = 0; i < ( times ); ++i ) { \
      code; \
   }

#endif

script "Main" enter {
   LOOP( Print( s: "Hello, World" ), 10 );
}
```

#### Predefined macros

Along with the standard C predefined macros, BCS defines a few of its own macros:

<table width="100%">
   <tr>
      <th>Macro</th>
      <th>Description</th>
   </tr>
   <tr>
      <td><code>__IMPORTED__</code></td>
      <td>
         <p>When a library is #imported, during the preprocessing of the library, the <code>__IMPORTED__</code> macro is present. Any file #included by the library will also see the <code>__IMPORTED__</code> macro. The value of the <code>__IMPORTED__</code> macro is <code>1</code>.</p>
         <p>The <code>__IMPORTED__</code> macro can be used to do different things depending on whether the library is being compiled or is imported:</p>
         <pre><code>#ifdef __IMPORTED__
   // Do something when the library is imported.
#else
   // Do something when the library is being compiled.
#endif</code></pre>
         </td>
   </tr>
   <tr>
      <td><code>__INCLUDED__</code></td>
      <td>
         <p>When a file is #included, during the preprocessing of the file, the <code>__INCLUDED__</code> macro is present. The value of the <code>__INCLUDED__</code> macro is <code>1</code>.</p>
         <p>The following example uses the <code>__INCLUDED__</code> macro to force the user to #include a file:</p>
<pre><code>#ifndef __INCLUDED__
   #error this file must be #included 
#endif</code></pre>
      </td>
   </tr>
</dl>
