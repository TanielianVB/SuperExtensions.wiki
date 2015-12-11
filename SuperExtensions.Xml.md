Extensions on the SuperExtensions.Xml namespace.

# NuGet [![NuGet](https://img.shields.io/nuget/v/SuperExtensions.Xml.svg)](https://www.nuget.org/packages/SuperExtensions.Xml/) [![NuGet](https://img.shields.io/nuget/dt/SuperExtensions.Xml.svg)](https://www.nuget.org/packages/SuperExtensions.Xml/)
To install [Super Extensions Xml](https://www.nuget.org/packages/SuperExtensions.Xml/), run the following command in the [Package Manager Console](http://docs.nuget.org/consume/package-manager-console)
```PowerShell
PM> Install-Package SuperExtensions.Xml
```

# Methods
## \<T\>
### .ToXml
```C#
where T : new()
```
##### Original
```C#
TestClass test = new TestClass { TestIntProperty = 1, TestStringProperty = "Test" };

string xml = null;

var serializer = new XmlSerializer(typeof(TestClass));
using (var writer = new StringWriter())
{
    serializer.Serialize(writer, test);
    xml = writer.ToString();
}
```
##### Extension
```C#
var test = new TestClass { TestIntProperty = 1, TestStringProperty = "Test" };

var xml = test.ToXml();
```
## string
### .FromXml\<T\>
```C#
where T : new()
```
##### Original
```C#
string xml = ... ;

TestClass test;

var serializer = new XmlSerializer(typeof(TestClass));
using (var reader = new StringReader(xml))
{
    test = (TestClass)serializer.Deserialize(reader);
}
```
##### Extension
```C#
string xml = ... ;

var test = xml.FromXml<TestClass>();
```