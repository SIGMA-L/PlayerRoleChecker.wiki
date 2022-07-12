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