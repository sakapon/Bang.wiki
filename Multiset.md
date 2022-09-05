## Basic Operations

### Get By Item Range

```
- GetFirstGeq(T item) -> T
- GetLastLeq(T item) -> T

- GetFirstIndexGeq(T item) -> long
- GetLastIndexLeq(T item) -> long

- GetCountGeq(T item) -> long
- GetCountLeq(T item) -> long

- GetCountLt(T item) -> long
- GetCount(T startItem, T endItem) -> long
```

### Get By Item

```
- GetFirstIndex(T item) -> long
- GetLastIndex(T item) -> long

- Contains(T item) -> bool
- GetCount(T item) -> long
```

### Get By Index

```
- GetAt(long index) -> T
- GetFirst() -> T
- GetLast() -> T
```

### Get Items

```
- GetItems()
- GetItems(T startItem, T endItem)
- GetItemsByIndex(long startIndex, long endIndex)
```

### Add Item

```
- Add(T item, long delta) -> bool
- Remove(T item, long delta) -> bool
- Set(T item, long count)
```

### Remove Item
戻り値が `T` である `GetXxx` に対して `RemoveXxx` が定まる。

### Secondary Methods

```
- GetFirstIndexGeq(x) = GetCountLt(x) = Count - GetCountGeq(x)
- GetLastIndexLeq(x) = GetCountLeq(x) - 1
```
