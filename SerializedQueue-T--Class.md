# SerializedQueue<T>
This queue behaves exactly the same as normal .NET Queue<T>, but this queue is serialisable.<br><br>
This wiki only introduces fields that are not in the original Queue<T>. 

## Constructors
1. **SerializedQueue<T>()** -- Initialises a new instance of the SerializedQueue<T> class that is empty and has the default initial capacity.  
2. **SerializedQueue<T>(IEnumerable<T>)** -- Initialises a new instance of the SerializedQueue<T> class that contains elements copied from the specified collection and has sufficient capacity to accommodate the number of elements copied.  
3. **SerializedQueue<T>(Int32)** -- Initialises a new instance of the SerializedQueue<T> class that is empty and has the specified initial capacity.  

## Properties
1. **IsEmpty** -- Determines whether the SerializedQueue<T> has no element.

## Methods
1. **OnBeforeSerialize()** -- Called before the SerializedQueue<T> is serialised and the data in the SerializedQueue<T> is transformed into something Unity understands.
2. **OnAfterDeserialize()** -- Called after the SerializedQueue<T> is serialised and the deserialised data in the SerializedQueue<T> is transformed back into SerializedQueue<T> type.






