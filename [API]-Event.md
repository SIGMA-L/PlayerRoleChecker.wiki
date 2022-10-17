# イベント

## 補足
<li> Spigotのイベントマネージャーを使用してイベントを送っています

## 目次
- [JoinEvent](https://github.com/SIGMA-L/PlayerRoleChecker/wiki/%5BAPI%5D-Event#joinevent-%E4%BE%8B%EF%BC%91--%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%81%AE%E8%AA%8D%E8%A8%BC%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)
- [CheckSkippedEvent](https://github.com/SIGMA-L/PlayerRoleChecker/wiki/%5BAPI%5D-Event#checkskippedevent-%E4%BE%8B%EF%BC%92--%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%81%AE%E8%AA%8D%E8%A8%BC%E3%81%8C%E3%82%B9%E3%82%AD%E3%83%83%E3%83%97%E3%81%95%E3%82%8C%E3%81%9F%E3%81%93%E3%81%A8%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B)

##  [JoinEvent] 例１ ➖ プレイヤーの認証を取得する

### 注意事項
- スキップされた場合はこのイベントは実行されません。 代わりに `CheckSkippedEvent` が実行されます

### コード
```
    @EventHandler
    public void onJoinEvent(JoinEvent event) {
        if (event.getType() == JoinEventType.SUCCESS) {
            Bukkit.getLogger().info("ユーザー: " + event.getUUID() + " の認証に成功しました");
        } else {
            Bukkit.getLogger().info("ユーザー: " + event.getUUID() + " の認証に失敗しました (Reason: " + event.getType().name() + ")");
        }
    }
```

## [CheckSkippedEvent] 例２ ➖ プレイヤーの認証がスキップされたことを確認する

### コード
```
    @EventHandler
    public void onCheckSkippedEvent(CheckSkippedEvent event) {
        Bukkit.getLogger().info("ユーザーのチェックがスキップされました (Reason: " + event.getReason() + ")");
    }
```