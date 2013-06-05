Terra's features are very similar to C, and thus the easiest way to learn what terra can do is to compare it to C.

Note: This page is about the actual terra code, used inside terra functions. Terra has many more lua- and metaprogramming-related features not documented here.

#Types
<table>
  <tr>
    <th>C</th><th>terra</th>
  </tr>
  <tr> <td>int, int8_t, int16_t, int32_t, int64_t</td> <td>int, int8, int16, int32, int64</td> </tr>
  <tr> <td>unsigned int, uint8_t, uint16_t, uint32_t, uint64_t</td> <td>uint, uint8, uint16, uint32, uint64</td> </tr>
  <tr> <td> stdbool.h bool</td> <td>bool</td> </tr>
  <tr> <td>float, double</td> <td>float, double</td> </tr>
  </tr></table><table>
</table>

#Features
<table style="border: 1pt solid;">
  <tr>
    <th width=100>Feature</th><th>C</th><th>terra</th><th width=200>Remark</th>
  </tr>
  <tr>
    <td>Function Declaration</td>
    <td>void main(int argc, char** argv) {<br>&emsp;[...]<br>} </td>
    <td>terra main(argc : int, argv : &rawstring)<br>&emsp;[...]<br>end </td>
  </tr>
  <tr>
    <td>Variable Declaration</td>
    <td>int foo</td>
    <td>var foo : int</td>
  </tr>
  <tr>
    <td>Type Inference</td>
    <td>int foo = 10;</td>
    <td>var foo = 10</td>
  </tr>
  <tr>
    <td>Strings</td>
    <td>int foo = "abc";</td>
    <td>var foo = "abc"<br>var foo= 'abc'</td>
    <td>As in lua, both " and ' can be used to delimit strings.</td>
  </tr>
  <tr>
    <td>Characters</td>
    <td>char foo = 'a';</td>
    <td>var foo = "a"[0]</td>
    <td>Character literals seem not to be supported.</td>
  </tr>
  <tr>
    <td>Pointer Types</td>
    <td>int *foo;</td>
    <td>var foo : &int</td>
  </tr>
  <tr>
    <td>Dereferencing</td>
    <td>a = *foo;</td>
    <td>a = @foo</td>
  </tr>
  <tr>
    <td>Adress Of</td>
    <td>a = &foo;</td>
    <td>a = &foo</td>
  </tr>
  <tr>
    <td>Function Pointer Types</td>
    <td>int (*fname)(bool, char)</td>
    <td>fname : {bool, char}->int</td>
    <td>Multi-returns are also possible, e.g. {bool, char}->{int,char}</td>
  <tr>
    <td>Global Variable Declaration</td>
    <td>int foo = 10;</td>
    <td>global("foo", 10)</td>
    <td>Must be called in lua context</td>
  </tr>
  <tr>
    <td>Access Global Variables</td>
    <td>foo = 10; a = foo;</td>
    <td>[foo] = 10; a = [foo]</td>
    <td>See <a href="https://github.com/zdevito/terra/wiki/Terra-for-C-Programmers#escapes">Escapes</a></td>
  </tr>
  <tr>
    <td>Include</td>
    <td>#include "foo.h"</td>
    <td>terralib.includec "foo.h"</td>
    <td>Must be called in lua context</td>
  </tr>
  <tr>
    <td>Linking</td>
    <td><i>ld on the command line</i></td>
    <td>terralib.linklibrary("libraryname")</td>
    <td>Must be called in lua context. See footnote [1]</td>
  </tr>
  <tr>
    <td>Struct Declaration</td>
    <td>struct bar {<br>&emsp;int foo;<br>&emsp;int baz<br>}</td>
    <td>struct bar {<br>&emsp;foo : int;<br>&emsp;baz : int<br>}</td>
    <td>Must be defined outside function.<br>Members must be separated by ";"</td>
  </tr>
  <tr>
    <td>Unions</td>
    <td>struct bar {<br>&emsp;union un {<br>&emsp;&emsp;int foo;<br>&emsp;&emsp;int baz<br>&emsp;}<br>}</td>
    <td>struct bar {<br>&emsp;union un {<br>&emsp;&emsp;foo : int;<br>&emsp;&emsp;baz : int<br>&emsp;}<br>}</td>
    <td>Only applicable inside struct.</td>
  </tr>
  <tr>
    <td>Member Access</td>
    <td>foo.bar</td>
    <td>foo.bar</td>
  </tr>
  <tr>
    <td>Struct Pointer Access</td>
    <td>foo->bar</td>
    <td>foo.bar</td>
  </tr>
  <tr>
    <td>sizeof</td>
    <td>sizeof(int);<br>sizeof(int*);</td>
    <td>sizeof(int)<br>sizeof([&int])</td>
    <td>See <a href="https://github.com/zdevito/terra/wiki/Terra-for-C-Programmers#escapes">Escapes</a></td>
  </tr>
</table>

[1] Terra also has two more options for linking:
* Directly output ".o" files, which can be linked the traditional way. 
* Embed terra into your C application, and link your required libraries while building it.

To load libraries from your current working directory on linux, add it to your LD_LIBRARY_PATH environment variable.

#Escapes
One thing to look out for when using terra are escapes. They are explained in detail [here](http://terralang.org/api.html#escapes).

In essence, any type and global variable in terra is a _lua_ value. The fact that something should be a lua value can be explicitly stated by surrounding it with [ ]. 

Usually the compiler notices lua values by itself, e.g. ``var a : &int``, but in other cases you have to give it a helping hand, e.g. `sizeof([&int])` or `printf("%s\n", [myglobal])`.

#Example
Terra mixes lua with a low-level programming language, so it can be a bit confusing to set it up. Here's a "boilerplate" example to get you started.
```lua
-- include a few C headers
local C = terralib.includec("stdio.h")
local SDL = terralib.includec("SDL/SDL.h")

-- include a C library
terralib.linklibrary("libSDL.so")

-- define a global
global("foo", 50)

terra main()
    C.printf("hello, world\nglobal foo=%d\n", [foo])
end

main()
```