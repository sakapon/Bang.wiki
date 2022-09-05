## Basic Operations

### Get/Remove Node

```
- GetFirst()
- GetLast()

Binary Search:
- GetFirst(Func<T, bool> predicate)
- GetLast(Func<T, bool> predicate)

By Index:
- GetAt(int index)
```

### Get Index

```
Binary Search:
- GetFirstIndex(Func<T, bool> predicate)
- GetLastIndex(Func<T, bool> predicate)
- GetCount(Func<T, bool> startPredicate, Func<T, bool> endPredicate)
```

### Get/Remove Items

```
- GetItems()

Binary Search:
- GetItems(Func<T, bool> startPredicate, Func<T, bool> endPredicate)

By Index:
- GetItems(int startIndex, int endIndex)
```

### Add Item(s)

```
- Add(T item)

Plural:
- AddItems(IEnumerable<T> items)
```
