## Quick & Dirty service for testing

> [!WARNING]
> Not for production

setup `.env` with:
```
IRC_USERNAME=ircbot
IRC_PASSWORD=botirc
IRC_HOST=irc.example.com
IRC_PORT=6697
```

Script to run it as an ad-hoc systemd service:
```
#! /bin/bash

set -o allexport
source .env
set +o allexport

systemd-run --user \
    --pty --same-dir --wait --collect \
    --service-type=exec \
    --property=RestartSec=5s \
    --unit ircbot-gleam \
    --setenv=IRC_USERNAME \
    --setenv=IRC_PASSWORD \
    --setenv=IRC_HOST --setenv=IRC_PORT \
    gleam run
```
> This allows us to play with firewall rules just for this one service.

## Test with the NFT firewall

We can test how it behaves on silently dropped connections with the following nft firewall script:
```
# test-drop.nft
table ip ircbot
delete table ip ircbot

table ip ircbot {
  chain incoming {
    type filter hook input priority filter; policy accept;

    socket cgroupv2 level 5 "user.slice/user-1000.slice/user@1000.service/app.slice/ircbot-gleam.service" counter
    socket cgroupv2 level 5 "user.slice/user-1000.slice/user@1000.service/app.slice/ircbot-gleam.service" drop
  }
}
```
To load it, do:
```sh
sudo nft delete table ip ircbot
sudo nft -f test-drop.nft
sudo nft -a list chain ip ircbot incoming
```