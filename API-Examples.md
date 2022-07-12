# APIの例 (API Examples):

### UUIDでDiscord IDを取得する (Get Discord ID From UUID):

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


### カスタマイズ可能なSQL (Customizable SQL):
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