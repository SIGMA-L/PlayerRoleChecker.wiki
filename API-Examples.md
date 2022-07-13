# APIの例 (API Examples):

### UUIDでDiscord IDを取得する

```
public class example extends JavaPlugin {

    @Override
    public void onEnable() {
        PlayerRoleCheckerAPI.getConnectorAPI()
                .getPlayerData()
                /* random user uuid */
                .asyncDiscordId(UUID.randomUUID(), result -> {
                    System.out.printf("User Discord ID: %s%n", result);
                });
    }
}
```


### SQLの保存 / 取得を独自の物に変更する
```
public class example extends JavaPlugin {

    @Override
    public void onEnable() {
        PlayerRoleCheckerAPI.getConnectorAPI()
                .getCustomDataBase()
                .setBypass(new CustomBypassTable());
    }
    
    public static class CustomBypassTable implements ConnectorBypassTable {

        @Override
        public String getUUID(UUID uuid) {
            return null;
        }

        @Override
        public String getUUID(String uuid) {
            return null;
        }

        @Override
        public void put(String uuid) {

        }

        @Override
        public void remove(UUID uuid) {

        }

        @Override
        public void remove(String uuid) {

        }

        @Override
        public Connection getConnection() throws SQLException {
            return null;
        }

        @Override
        public void setConnection(Connection connection) {

        }
    }
}
```