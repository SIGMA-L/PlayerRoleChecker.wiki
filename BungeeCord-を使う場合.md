# spigot.yml での変更:

`bungeecord: false` の項目を `bungeecord: true` に変更してください

```
settings:
  moved-too-quickly-threshold: 100.0
  filter-creative-items: true
  moved-wrongly-threshold: 0.0625
  player-shuffle: 0
  late-bind: false
  int-cache-limit: 1024
  netty-threads: 4
  sample-count: 12
  bungeecord: false
  ...
```

## 変更しなかった場合

UUIDの生成がBungeeCord内部での生成になるのでバグが発生します