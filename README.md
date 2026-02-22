# template

# STARTUP
### Build-1
```
java -Duser.timezone=America/Sao_Paulo -Dfile.encoding=UTF-8 -Xms800M -XX:MaxRAMPercentage=90.0 -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.newgen.generation=1 -Dcontroller.serverId=build-1 -Dmap.type=build -DMONGO_URI="mongodb://admin:%40palace.25.pass.mp@mongodb.palacesky.com:27017/?authSource=admin" -DMONGO_DB="controller" -DREDIS_HOST="redis.palacesky.com" -DREDIS_PORT="6379" -DREDIS_PASSWORD="@palace.25.pass.rp" -DREDIS_DATABASE="0" -DREDIS_SSL="false" -jar server.jar
```

### Login-1
```
java -Duser.timezone=America/Sao_Paulo -Dfile.encoding=UTF-8 -Xms800M -XX:MaxRAMPercentage=90.0 -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.newgen.generation=1 -Dcontroller.serverId=login-1 -Dmap.type=login -DMONGO_URI="mongodb://admin:%40palace.25.pass.mp@mongodb.palacesky.com:27017/?authSource=admin" -DMONGO_DB="controller" -DREDIS_HOST="redis.palacesky.com" -DREDIS_PORT="6379" -DREDIS_PASSWORD="@palace.25.pass.rp" -DREDIS_DATABASE="0" -DREDIS_SSL="false" -jar server.jar
```

### Lobbu-1
```
java -Duser.timezone=America/Sao_Paulo -Dfile.encoding=UTF-8 -Xms800M -XX:MaxRAMPercentage=90.0 -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.newgen.generation=1 -Dcontroller.serverId=lobby-1 -Dmap.type=lobby -DMONGO_URI="mongodb://admin:%40palace.25.pass.mp@mongodb.palacesky.com:27017/?authSource=admin" -DMONGO_DB="controller" -DREDIS_HOST="redis.palacesky.com" -DREDIS_PORT="6379" -DREDIS_PASSWORD="@palace.25.pass.rp" -DREDIS_DATABASE="0" -DREDIS_SSL="false" -jar server.jar
```

### Proxy
```
java -Duser.timezone=America/Sao_Paulo -Dfile.encoding=UTF-8 -DPTERODACTYL_PANEL_URL=https://vps.palacesky.com -DPTERODACTYL_API_KEY=ptlc_xkVJ5WDWVGk9cOl4eAxmv4rP1ZrtOg706afTsyIFaKM -DPTERODACTYL_APP_KEY=ptla_bYm8uh73EgKLDg5UrP7G01NOhZ0BwDQLrjQZBqs4Fni -DPTERODACTYL_OWNER_USER_ID=3 -DPTERODACTYL_LOBBY_NEST_ID=1 -DPTERODACTYL_LOBBY_EGG_ID=5 -DPTERODACTYL_DEFAULT_LOCATION_ID=1 -DRUN_SESSION_REAPER=true -Xms800M -XX:MaxRAMPercentage=90.0 -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Dcontroller.proxyId=proxy-1 -DMONGO_URI="mongodb://admin:%40palace.25.pass.mp@mongodb.palacesky.com:27017/?authSource=admin" -DMONGO_DB="controller" -DREDIS_HOST="redis.palacesky.com" -DREDIS_PORT="6379" -DREDIS_PASSWORD="@palace.25.pass.rp" -DREDIS_DATABASE="0" -DREDIS_SSL="false" -jar velocity.jar
```
