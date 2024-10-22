Since the bot itself can't configure soju, add servers and join channels, we need to configure soju manually:
```
# create a user
sojuctl user create -username ircbot -password botirc

# connect to a network
sojuctl user run ircbot network create -addr irc.libera.chat -name libera

# join a channel
sojuctl user run ircbot channel create ##ircbot-test -network libera
# or
sojuctl user run ircbot network quote libera 'join ##ircbot-test'
```
> See [soju.1](https://soju.im/doc/soju.1.html#IRC_SERVICE) for available user commands to soju.