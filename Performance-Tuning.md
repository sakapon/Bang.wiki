## Graphs.Spp
- `EqualityComparer<TVertex>.Default.Equals` をキャッシュする代わりに `EqualityComparer<TVertex>.Default` をキャッシュする
  - 効果不明
- GridMap や GridListMap で、ジャグ配列の代わりに矩形配列を使う
  - 遅くなるっぽい
- `(int, int)` の代わりに Point を使う
- UnweightedEdge をコスト 0 の Edge とする
