Extensions on the SuperExtensions.Xml namespace.
# \<T\>
## .ToXml
```C#
where T : class, new()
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
# string
## .FromXml\<T\>
```C#
where T : class, new()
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