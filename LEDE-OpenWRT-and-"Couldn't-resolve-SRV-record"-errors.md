If you're running LEDE/OpenWRT on your router and p2p refuses to start up properly giving this error message:

```
Couldn't resolve SRV record
```

Make sure to check the advanced settings in your DHCP/DNS configuration. Here's what mine looks like:

![correct settings](./correct-settings.png)

Notice that the `Filter useless` setting (4th from the top) is unchecked. If checked p2p will have problems resolving SRV records. Uncheck and press the `Save and Apply` button. Watch your p2p daemon come back to life.