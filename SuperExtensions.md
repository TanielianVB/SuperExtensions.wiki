Extensions on the SuperExtensions namespace.
# Int
## .Pow
##### Original
```c#
int i = Convert.ToInt32(Math.Pow(2, 2));
```
##### Extension
```c#
int i = 2.Pow(2);
```
# String
## .IsNullOrEmpty
##### Original
```c#
string str = "";
...
if (string.IsNullOrEmpty(str)) { ... }
```
##### Extension
```c#
string str = "";
...
if (str.IsNullOrEmpty()) { ... }
```
## .IsNullOrWhiteSpace
##### Original
```c#
string str = "";
...
if (string.IsNullOrWhiteSpace(str)) { ... }
```
##### Extension
```c#
string str = "";
...
if (str.IsNullOrWhiteSpace()) { ... };
```