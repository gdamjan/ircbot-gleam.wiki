To configure soju for the bot, create a user:
```
sojuctl user create -username ircbot -password botirc
sojuctl user run ircbot network create -addr irc.libera.chat -name libera
sojuctl user run ircbot channel create ##ircbot-test -network libera
```