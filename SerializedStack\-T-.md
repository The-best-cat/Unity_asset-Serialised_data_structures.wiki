# SerializedStack\<T>
This queue behaves exactly the same as normal .NET Stack\<T>, but this queue is serialisable.<br><br>

## Constructors
1. **SerializedStack\<T>()** -- Initialises a new instance of the SerializedStack\<T> class that is empty and has the default initial capacity.  
2. **SerializedStack\<T>(IEnumerable<T>)** -- Initialises a new instance of the SerializedStack\<T> class that contains elements copied from the specified collection and has sufficient capacity to accommodate the number of elements copied.  
3. **SerializedStack\<T>(Int32)** -- Initialises a new instance of the SerializedStack\<T> class that is empty and has the specified initial capacity.  

## Properties
1. **IsEmpty** -- Determines whether the SerializedStack\<T> has no element.

## Methods
1. **OnBeforeSerialize()** -- Called before the SerializedStack\<T> is serialised and the data in the SerializedStack\<T> is transformed into something Unity understands.
2. **OnAfterDeserialize()** -- Called after the SerializedStack\<T> is serialised and the deserialised data in the SerializedStack\<T> is transformed back into SerializedStack\<T> type.






