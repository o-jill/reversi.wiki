探索時に使うノードの形式
```javascript
{
  x: -1,  /* Integer, horizontal position to move. */
  y: -1,  /* Integer, vertical position to move. */
  hyoka: null,  /* Integer, value of this node. */
  best: null,  /* (node) Object, a node which has best move. */
  kyokumensu: 0,  /* Integer, number of evaluated nodes. */
  child: null /* Array,available next moves. */
}
```

途中

todo
- コード上もteban がない。