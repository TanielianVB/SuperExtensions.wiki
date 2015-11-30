Extensions on the SuperExtensions.Xml namespace.
# \<T\>
## .ToXml
```c#
where T : class, new()
```
##### Original
```c#
var test = new TestClass { TestIntProperty = 1, TestStringProperty = "Test" };
string xml = null;

var serializer = new XmlSerializer(typeof(TestClass));
using (var writer = new StringWriter())
{
    serializer.Serialize(writer, test);
    xml = writer.ToString();
}
```
##### Extension
```c#
var test = new TestClass { TestIntProperty = 1, TestStringProperty = "Test" };
var xml = test.ToXml();
```