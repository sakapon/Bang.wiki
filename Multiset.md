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

### Add Item

```
- Add(T item, int delta) -> bool
- Remove(T item, int delta) -> bool
- Set(T item, int count)
```

### Remove Item
戻り値が `T` である `GetXxx` に対して `RemoveXxx` が定まる。
