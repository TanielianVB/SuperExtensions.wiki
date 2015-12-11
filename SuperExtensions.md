Extensions on the SuperExtensions namespace.

# NuGet [![NuGet](https://img.shields.io/nuget/v/SuperExtensions.svg)](https://www.nuget.org/packages/SuperExtensions/) [![NuGet](https://img.shields.io/nuget/dt/SuperExtensions.svg)](https://www.nuget.org/packages/SuperExtensions/)
To install [Super Extensions](https://www.nuget.org/packages/SuperExtensions/), run the following command in the [Package Manager Console](http://docs.nuget.org/consume/package-manager-console)
```PowerShell
PM> Install-Package SuperExtensions
```

# Methods

## Int
### .Pow
##### Original
```c#
int i = Convert.ToInt32(Math.Pow(2, 2));
```
##### Extension
```c#
int i = 2.Pow(2);
```

## String
### .IsNullOrEmpty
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

### .IsNullOrWhiteSpace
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