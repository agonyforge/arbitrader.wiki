# XChange and Arbitrader

Arbitrader uses the [XChange](https://github.com/knowm/XChange) library to access the various exchanges. Not all exchanges support all the features Arbitrader requires, and not all of them have been added as dependencies to the project yet. If you want to try an exchange that isn't a dependency, please add it to `build.gradle` and try it out. If it works, please submit a pull request with your change so that others can benefit from it.

If the XChange implementation doesn't work with the bot because it is lacking features or has bugs, you will need to implement the missing functionality in the XChange project and submit a pull request there.