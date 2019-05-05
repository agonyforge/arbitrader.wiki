# Controlling Arbitrader at Runtime
Arbitrader has some limited support for controlling it while it runs. To interact with the bot directly, you can create empty files with special names. The bot will detect the file, act on it, and delete it.

## Exit the Current Trade

To force Arbitrader to exit the current trade, create a file named `force-close` in the directory where Arbitrader is running. In a few seconds you should see the bot close the trade.

Please note that if there are other trade opportunities open at the time, the bot may immediately enter a new trade.

## Exit When Idle

To make Arbitrader shut down whenever the current trade closes (or immediately if there is no active trade), create a file named `exit-when-idle` in the directory where Arbitrader is running.