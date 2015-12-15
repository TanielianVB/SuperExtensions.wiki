Extensions on the SuperExtensions.Json namespace.

# NuGet [![NuGet](https://img.shields.io/nuget/v/SuperExtensions.Json.svg)](https://www.nuget.org/packages/SuperExtensions.Json/) [![NuGet](https://img.shields.io/nuget/dt/SuperExtensions.Json.svg)](https://www.nuget.org/packages/SuperExtensions.Json/)
To install [Super Extensions Json](https://www.nuget.org/packages/SuperExtensions.Json/), run the following command in the [Package Manager Console](http://docs.nuget.org/consume/package-manager-console)
```PowerShell
PM> Install-Package SuperExtensions.Json
```

# Methods
## \<T\>
### .ToJson
##### Original
```C#
TestClass test = new TestClass { TestIntProperty = 1, TestStringProperty = "Test" };

string json = JsonConvert.SerializeObject(test);
```
##### Extension
```C#
var test = new TestClass { TestIntProperty = 1, TestStringProperty = "Test" };

var json = test.ToJson();
```
## string
### .FromJson\<T\>
##### Original
```C#
string json = ... ;

var test = JsonConvert.DeserializeObject<TestClass>(json);
```
##### Extension
```C#
string json = ... ;

var test = json.FromJson<TestClass>();
```