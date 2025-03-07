
<h3>Strong Types</h3>

When assigning a value to a variable, the type of the value must match the type of the variable.

The primitive types are: `int`, `fixed`, `bool`, and `str`.

<h4><code>raw</code> type</h4>

To be compatible with ACS, the `raw` type is introduced. The `raw` type behaves like the `int` type, but has the following additional characteristics:

* A value of `raw` type can be assigned to a variable of any primitive type, and a variable of `raw` type can accept a value of any primitive type.
* In binary operations, when one operand is of `raw` type and the other is of primitive type, the operand of primitive type is implicitly casted to the `raw` type.

A value of primitive type gets implicitly casted to `raw`. In a namespace block qualified with `strict`, no such implicit casting occurs.

<h4>Casts</h4>

You can force the compiler to treat a value of one type as a value of another type:

```
strict namespace {

script "Main" enter {
   Print( d: ( int ) "abc" );
   Print( s: ( str ) 0 );
}

}
```

<h4>Conversions</h4>

A value of one type can be converted to another type. A conversion looks like a function call: the type you want to convert to is the function name, and the value you want to convert is the argument.

<h5>Conversion to <code>int</code> type</h5>

<table>
  <tr>
    <th>Conversion</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>int( int <i>value</i> )</td>
    <td>Returns <i>value</i>.</td>
  </tr>
  <tr>
    <td>int( fixed <i>value</i> )</td>
    <td>Returns the whole part of <i>value</i> as an integer.</td>
  </tr>
  <tr>
    <td>int( bool <i>value</i> )</td>
    <td>Returns 1 if <i>value</i> is <code>true</code>; otherwise, returns 0.</td>
  </tr>
  <tr>
    <td>int( str <i>value</i> )</td>
    <td><em>Not currently supported.</em></td>
  </tr>
</table>

<h5>Conversion to <code>fixed</code> type</h5>

<table>
  <tr>
    <th>Conversion</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>fixed( int <i>value</i> )</td>
    <td>Returns a fixed-point number whose whole part is <i>value</i>.</td>
  </tr>
  <tr>
    <td>fixed( fixed <i>value</i> )</td>
    <td>Returns <i>value</i>.</td>
  </tr>
  <tr>
    <td>fixed( bool <i>value</i> )</td>
    <td>Returns 1.0 if <i>value</i> is <code>true</code>; otherwise, returns 0.0.</td>
  </tr>
  <tr>
    <td>fixed( str <i>value</i> )</td>
    <td><em>Not currently supported.</em></td>
  </tr>
</table>

<h5>Conversion to <code>bool</code> type</h5>

<table>
  <tr>
    <th>Conversion</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>bool( int <i>value</i> )</td>
    <td>Returns <code>false</code> if <i>value</i> is 0.0; otherwise, returns <code>true</code>.</td>
  </tr>
  <tr>
    <td>bool( fixed <i>value</i> )</td>
    <td>Returns <code>false</code> if <i>value</i> is 0; otherwise, returns <code>true</code>.</td>
  </tr>
  <tr>
    <td>bool( bool <i>value</i> )</td>
    <td>Returns <i>value</i>.</td>
  </tr>
  <tr>
    <td>bool( str <i>value</i> )</td>
    <td>Returns <code>false</code> if <i>value</i> is the empty string (<code>""</code>); otherwise, returns <code>true</code>.</td>
  </tr>
  <tr>
    <td>bool( reference <i>value</i> )</td>
    <td>Returns <code>false</code> if <i>value</i> is the null reference; otherwise, returns <code>true</code>.</td>
  </tr>
</table>

<h5>Conversion to <code>str</code> type</h5>

<table>
  <tr>
    <th>Conversion</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>str( int <i>value</i> )</td>
    <td>Same as: <code>StrParam( d: <i>value</i> )</code></td>
  </tr>
  <tr>
    <td>str( fixed <i>value</i> )</td>
    <td>Same as: <code>StrParam( f: <i>value</i> )</code></td>
  </tr>
  <tr>
    <td>str( bool <i>value</i> )</td>
    <td>Returns <code>""</code> if <i>value</i> is <code>true</code>; otherwise, returns <code>"1"</code>.</td>
  </tr>
  <tr>
    <td>str( str <i>value</i> )</td>
    <td>Returns <i>value</i>.</td>
  </tr>
</table>

<h4>Operations</h4>

In binary operations, the operands must be of the same type.

<h5>Operations of <code>fixed</code> type</h5>

<table>
   <tr>
   <th>Operation</th>
   <th>Result Type</th>
   <th>Description</th>
   </tr>
   <tr>
      <td><i>left</i> * <i>right</i></td>
      <td>fixed</td>
      <td>Same as: <code>FixedMul( <i>left</i>, <i>right</i> )</code></td>
   </tr>
   <tr>
      <td><i>left</i> / <i>right</i></td>
      <td>fixed</td>
      <td>Same as: <code>FixedDiv( <i>left</i>, <i>right</i> )</code></td>
   </tr>
</table>

<h5>Operations of <code>str</code> type</h5>

<table>
   <tr>
   <th>Operation</th>
   <th>Result Type</th>
   <th>Description</th>
   </tr>
   <tr>
     <td><i>left</i> == <i>right</i></td>
     <td>bool</td>
     <td>Same as: <code>( StrCmp( <i>left</i>, <i>right</i> ) == 0 )</code></td>
   </tr>
   <tr>
      <td><i>left</i> != <i>right</i></td>
      <td>bool</td>
      <td>Same as: <code>( StrCmp( <i>left</i>, <i>right</i> ) != 0 )</code></td>
   </tr>
   <tr>
      <td><i>left</i> &lt; <i>right</i></td>
      <td>bool</td>
      <td>Same as: <code>( StrCmp( <i>left</i>, <i>right</i> ) &lt; 0 )</code></td>
   </tr>
   <tr>
      <td><i>left</i> &lt;= <i>right</i></td>
      <td>bool</td>
      <td>Same as: <code>( StrCmp( <i>left</i>, <i>right</i> ) &lt;= 0 )</code></td>
   </tr>
   <tr>
      <td><i>left</i> &gt; <i>right</i></td>
      <td>bool</td>
      <td>Same as: <code>( StrCmp( <i>left</i>, <i>right</i> ) &gt; 0 )</code></td>
   </tr>
   <tr>
      <td><i>left</i> &gt;= <i>right</i></td>
      <td>bool</td>
      <td>Same as: <code>( StrCmp( <i>left</i>, <i>right</i> ) &gt;= 0 )</code></td>
   </tr>
   <tr>
      <td><i>left</i> + <i>right</i></td>
      <td>str</td>
      <td>Same as: <code>StrParam( s: <i>left</i>, s: <i>right</i> )</code></td>
   </tr>
   <tr>
      <td><i>left</i> += <i>right</i></td>
      <td>str</td>
      <td>Same as: <code>( <i>left</i> = StrParam( s: <i>left</i>, s: <i>right</i> ) )</code></td>
   </tr>
   <tr>
     <td><i>string</i>[ <i>index</i> ]</td>
     <td>int</td>
     <td>Same as: <code>GetChar( <i>string</i>, <i>index</i> )</code></td>
   </tr>
   <tr>
     <td>! <i>string</i></td>
     <td>bool</td>
     <td>Same as : <code>( StrCmp( <i>string</i>, "" ) == 0 )</code></td>
   </tr>
</table>

<h5>Operations of reference type</h5>

<table>
   <tr>
     <th>Operation</th>
     <th>Result Type</th>
     <th>Description</th>
   </tr>
   <tr>
     <td><i>left</i>&nbsp;==&nbsp;<i>right</i></td>
     <td>bool</td>
     <td>Returns <code>true</code> if <i>left</i> and <i>right</i> refer to the same object; otherwise, returns <code>false</code>.</td>
   </tr>
   <tr>
     <td><i>left</i> != <i>right</i></td>
     <td>bool</td>
     <td>Returns <code>true</code> if <i>left</i> and <i>right</i> refer to a different object; otherwise, returns <code>false</code>.</td>
   </tr>
   <tr>
      <td>! <i>operand</i></td>
      <td>bool</td>
      <td>Returns <code>true</code> if <i>operand</i> is the null reference; otherwise, returns <code>false</code>.</td>
   </tr>
   <tr>
      <td><i>operand</i> !!</td>
      <td>Reference</td>
      <td>See: <a href="https://github.com/zeta-group/zt-bcc/wiki/References#from-nullable-to-non-nullable">From nullable to non-nullable</a>.</td>
   </tr>
</table>

<h4>Functions</h4>

The `str` type has a function called `length()`. This function returns the length of the string:

```
strict namespace {

script "Main" enter {
   // Same as: Print( d: StrLen( "Hello, World!" ) );
   Print( d: "Hello, World!".length() ); // Output: 13
}

}
```

---

An array has a function called `length()`. This function returns the length of the array dimension:

```
strict namespace {

int a[] = { 1, 2, 3 };

script "Main" enter {
   Print( d: a.length() ); // Output: 3
}

}
```

<!--

<h4>Default initializers</h4>

When a variable does not have an initializer, it is initialized with a default value.

For `int` variables, the default initializer is 0.

For `fixed` variables, the default initializer is 0.0.

For `bool` variables, the default initializer is `false`.

For `str` variables, the default initializer is the string with index 0, which could be any string. Would be nice if the engine reserves index 0 for the empty string ("").

For mandatory reference variables, there is no default initializer; the variable must be initialized with a valid reference. For nullable reference variables, the default initializer is `null`.

For enumeration variables, the default initializer is the enumerator whose value is the default initializer of the base type. If no such enumerator exists, then there is no default initializer.

-->
