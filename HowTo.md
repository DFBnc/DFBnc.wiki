## Add a user

    /raw dfbnc adduser <username>
    /raw dfbnc passwd <username> <password>

## Connect to an IRC server as a new user

    /raw dfbnc servertype settype irc
    /raw dfbnc serverlist add <server>:<port>
    /raw dfbnc connect

## Connect to an IRC server using SSL

    /raw dfbnc serverlist add <server>:+<sslport>

## Set nickname and other information

    /raw dfbnc ircset nickname <nick>
    /raw dfbnc ircset username <username>
    /raw dfbnc ircset realname <full name>

## Enable backbuffers (replay of recent messages when connecting)

    /raw dfbnc serverset backbuffer <number of lines>
    /raw dfbnc serverset privatebackbuffer <number of lines>

## Create a subclient with a different password

    /raw dfbnc password <user>+<client> <password>
    /connect ircs://<user>+<client>:<password>@.../

## Limit which channels a subclient can see

    /raw dfbnc channelwhitelist <subclient> add <channel1>