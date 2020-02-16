# Controlling Arbitrader at Runtime
Arbitrader has some limited support for controlling it while it runs. To interact with the bot directly, you can create empty files with special names. The bot will detect the file, act on it, and delete it.

## Exit the Current Trade

To force Arbitrader to exit the current trade, create a file named `force-close` in the directory where Arbitrader is running. In a few seconds you should see the bot close the trade.

Please note that if there are other trade opportunities open at the time, the bot may immediately enter a new trade.

## Exit When Idle

To make Arbitrader shut down whenever the current trade closes (or immediately if there is no active trade), create a file named `exit-when-idle` in the directory where Arbitrader is running.

## Blackout Windows ([Being Tested](https://github.com/scionaltera/arbitrader/pull/122))

Sometimes exchanges are down for planned maintenance, or you may not want it to trade for other reasons. You can do that by specifying Blackout Windows.

To make Arbitrader avoid trading on an exchange during a period of time that you specify, create a file named `blackout` in the directory where Arbitrader is running. Each line of the file should be a comma separated list with exactly three elements: the name of the exchange, the start date and the end date. The file may have as many lines as you want, although an excessively large file may impact performance. It is safe to edit or delete the file while Arbitrader is running, without restarting.

```
Kraken,2020-02-15T11:11:00-07:00,2020-02-15T23:11:00-07:00
```

You can find the name of the exchange in any log message from Arbitrader where it mentions the exchange. It must exactly match or the bot will not respect your blackout window.

The format for the dates is the standard [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) format.