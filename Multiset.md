## Basic Operations

### Get By Item Range

```
- GetFirstGeq(T item) -> T
- GetLastLeq(T item) -> T

- GetFirstIndexGeq(T item) -> long
- GetLastIndexLeq(T item) -> long
- GetCount(T startItem, T endItem) -> long
```

### Get By Item

```
TBD
```

### Get By Index

```
- GetAt(int index) -> T
- GetFirst() -> T
- GetLast() -> T
```

### Get Items

```
- GetItems()
- GetItems(T startItem, T endItem)
- GetItemsByIndex(int startIndex, int endIndex)
```

### Add Item

```
- Add(T item, int delta) -> bool
- Remove(T item, int delta) -> bool
- Set(T item, int count)
```

### Remove Item
戻り値が `T` である `GetXxx` に対して `RemoveXxx` が定まる。
