# SerializedPriorityQueue\<TElement, TPriority>
Represents a collection of items that have a value and a priority. On dequeue, the item with the highest priority is removed.

## Constructors
1. **SerializedPriorityQueue\<TElement, TPriority>()** -- Initialises a new instance of the SerializedPriorityQueue\<TElement, TPriority>class.
2. **SerializedPriorityQueue\<TElement, TPriority>(IComparer<TPriority>)** -- Initialises a new instance of the SerializedPriorityQueue\<TElement, TPriority> class with the specified custom priority comparer.
3. **SerializedPriorityQueue\<TElement, TPriority>(IEnumerable<\(TElement, TPriority)>, IComparer\<TPriority> = null)** -- Initialises a new instance of the SerializedPriorityQueue\<TElement, TPriority> class that is populated with the specified elements and priorities, and with the optionally specified custom priority comparer.
4. **SerializedPriorityQueue\<TElement, TPriority>(Int32, IComparer\<TPriority> = null)** -- Initialises a new instance of the SerializedPriorityQueue\<TElement, TPriority> class with the specified initial capacity and optionally specified custom priority comparer.

## Properties
1. **Count** -- Gets the number of elements contained in the SerializedPriorityQueue\<TElement, TPriority>.
2. **IsEmpty** -- Determines whether the SerializedPriorityQueue\<TElement, TPriority> has no element.
3. **Comparer** -- Get the priority comparer used by the SerializedPriorityQueue\<TElement, TPriority>.

## Methods
1. **Clear()** -- Removes all items from the SerializedPriorityQueue\<TElement, TPriority>.
2. **ChangePriority(TElement, TPriority)** -- Changes the priority of the specified element in the SerializedPriorityQueue\<TElement, TPriority>.
3. **ContainsElement(TElement)** -- Determines whether an element is in the SerializedPriorityQueue\<TElement, TPriority>.
4. **ContainsElementWithPriority(TElement, TPriority)** -- Determines whether an element with a specified priority is in the SerializedPriorityQueue\<TElement, TPriority>.
5. **Dequeue** -- Removes and returns the minimal element from the SerializedPriorityQueue\<TElement, TPriority> - that is, the element with the highest priority.
6. **Enqueue(TElement, TPriority)** -- Adds the specified element with associated priority to the SerializedPriorityQueue\<TElement, TPriority>.
7. **IndexOfElement(TElement)** -- Searches for the specified element and returns the zero-based index of the first occurrence within the entire SerializedPriorityQueue\<TElement, TPriority>.
8. **IndexOfElementWithPriority(TElement, TPriority)** -- Searches for the specified element with a specified priority and returns the zero-based index of the first occurrence within the entire SerializedPriorityQueue\<TElement, TPriority>.
9. **OnAfterDeserialize()** -- Called after the SerializedQueue\<T> is serialised and the deserialised data in the SerializedQueue\<T> is transformed back into SerializedQueue\<T> type.
10. **OnBeforeSerialize()** -- Called before the SerializedQueue\<T> is serialised and the data in the SerializedQueue\<T> is transformed into something Unity understands.
11. **Peek()** -- Returns the minimal element from the SerializedPriorityQueue\<TElement, TPriority> without removing it.
12. **RemoveElement(TElement, TElement, TPriority)** -- Removes the first occurrence of the specified element.
13. **TryDequeue(TElement, TPriority)** -- Removes the minimal element from the SerializedPriorityQueue\<TElement, TPriority>, and copies it and its associated priority to the element and priority arguments.
14. **TryPeek(TElement, TPriority)** -- Returns a value that indicates whether there is a minimal element in the SerializedPriorityQueue\<TElement, TPriority>, and if one is present, copies it and its associated priority to the element and priority arguments. The element is not removed from the SerializedPriorityQueue\<TElement, TPriority>.






