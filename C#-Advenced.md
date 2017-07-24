# Indexer Methods

C# language provides the capability to design custom classes and structures that may be indexed just like a standard array, by defining an indexer method.

`// Add the indexer to the existing class definition.
public class PersonCollection : IEnumerable
{
   private ArrayList arPeople = new ArrayList();
   // Custom indexer for this class.
   public Person this[int index]
   {
      get { return (Person)arPeople[index]; }
      set { arPeople.Insert(index, value); }
   }
...
}`