<h3>Usage</h3>

<pre>
./zt-bcc [<i>options</i>] <i>source-file</i> [<i>object-file</i>]
</pre>

<h4>Options</h4>

<table>
  <tr>
    <th>Option</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>-acc-err</td>
    <td>On error, create an error file like one created by the acc compiler.</td>
  </tr>
  <tr>
    <td>-acc-stats</td>
    <td>Show compilation statistics like those shown by the acc compiler.</td>
  </tr>
  <tr>
    <td>-h</td>
    <td>Show help information.</td>
  </tr>
  <tr>
    <td>-i <i>directory</i></td>
    <td rowspan="2">Add a directory to search in for files.</td>
  </tr>
  <tr>
    <td>-I <i>directory</i></td>
  </tr>
  <tr>
    <td>-one-column</td>
    <td>Start column position at 1. Default is 0.</td>
  </tr>
  <tr>
    <td>-tab-size&nbsp;<i>size</i></code></td>
    <td>Specify the width of the tab character.</td>
  </tr>
  <tr>
    <td>-strip-asserts</td>
    <td>Do not include asserts in object file. (Asserts will not be executed at run-time.)</td>
  </tr>
  <tr>
    <td>-E</td>
    <td>Do preprocessing only.</td>
  </tr>
  <tr>
    <td>-D <i>name</i></td>
    <td>Create a macro with the specified name. The macro will be defined as <code>1</code>. The macro will only be available during the preprocessing of the main library.</td>
  </tr>
  <tr>
    <td>-l <i>library</i></td>
    <td>Create a link to the specified library. This is the same as: <code>#linklibrary "<i>library</i>"</code></td>
  </tr>
</table>

<h4>Cache options</h4>

<table>
  <tr>
    <th>Option</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>-cache</td>
    <td>Enable caching of libraries. Only imported libraries are cached.</td>
  </tr>
  <tr>
    <td>-cache-dir <i>directory</i></td>
    <td>Store cache-related files in the specified directory. If one is not specified, a system-default temporary directory will be used.</td>
  </tr>
  <tr>
    <td>-cache-lifetime<br />&nbsp;&nbsp;&nbsp;<i>duration</i></td>
    <td>Keep a library cached for the specified duration. The duration is measured in hours.</td>
  </tr>
  <tr>
    <td>-cache-print</td>
    <td>Show the contents of the cache.</td>
  </tr>
  <tr>
    <td>-cache-clear</td>
    <td>Delete all cached library files.</td>
  </tr>
</table>

### Using ZT-BCC with SLADE

[SLADE](https://github.com/sirjuddington/SLADE) supports using BCC as an ACS compiler. The following sections describe how to make SLADE use ZT-BCC. 

Download the [latest version](https://github.com/zeta-group/zt-bcc/releases/latest) of ZT-BCC. Create a new folder, naming it whatever you want. Then extract the contents of the ZIP file into the folder you just created. 

#### Setting up ZT-BCC with SLADE

The following steps describe how to configure SLADE to use ZT-BCC:

<ol>
  <li>Start SLADE</li>
  <li>Open the SLADE Preferences window</li>
  <li>Open the Scripting page, then open the ACS page</li>
  <li>Press the Browse button, then go to your ZT-BCC folder and select the zt-bcc executable file</li>
  <li>Press Apply</li>
</ol>

#### Limitations

SLADE only exports files it recognizes as ACS (typically by having the .acs extension) so the compiler can see them. This means that ZT-BCC can only include files if they have the .acs extension when used with SLADE, so all #included/imported files must have the .acs extension, and not .bcs/.h.
This is a SLADE problem and there's currently no documented way around it.

