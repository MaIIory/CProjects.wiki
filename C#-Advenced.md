# Indexer Methods

C# language provides the capability to design custom classes and structures that may be indexed just like a standard array, by defining an indexer method.

`// Add the indexer to the existing class definition.
public class PersonCollection : IEnumerable<br/>
<t/>{<br/>
private ArrayList arPeople = new ArrayList();<br/>
// Custom indexer for this class.<br/>
public Person this[int index]<br/>
{<br/>
get { return (Person)arPeople[index]; }<br/>
set { arPeople.Insert(index, value); }<br/>
}<br/>
...<br/>
}<br/>`