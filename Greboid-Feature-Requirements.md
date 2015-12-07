# Greboid Feature Requirements

## Randomly let me know and not bug server for

  * ~~[Must] my away status~~
  * ~~[Must] 001-005~~
  * ~~[Must] channels + users~~
  * ~~[Must] channel modes~~
  * ~~[Must] channel topics~~
  * ~~[Must] user modes~~
  * ~~[Important] topic timestamp~~
  * ~~[Important] topic creator~~
  * ~~[Important] channel timestamp~~
  * ~~[Must] current nick~~
  * ~~[Must] current host~~

## Features
  * [Extras] Dcc proxying? if so global command to disable aswell as client specific!

## Commands
  * [Extras] Admin Commands
    * [Extras] Broadcasts
    * ~~[Extras] Edit all global settings~~
  * ~~Client Commands~~
    * ~~[Important] Manage all account settings~~

## Global Settings
  * ~~[Extras] Suspended user list~~ - `/dfbnc show users | i [Suspended`
  * ~~[Extras] Admin user list~~ - `/dfbnc show users | i [Admin`
  * [Extras] Logging enable
  * [Extras] Lock server list (3 way, Yes, No, Part)
     * [Extras] Server list (for the above)
        * Automatically add the said servers to the users list
           * locked dont allow the list to be altered
           * if not locked allow the list to be changed
           * if part locked allow users to add/remove servers to their own list but not remove the global ones
  * [Extras] Lock channel list (3 way, Yes, No, Part) This is network specific, most probably tied to the server locking above.
     * [Extras] Channel list  (for the above)
        * Automatically add the said channels to the users list, if locked or part locked users are not allowed to part the said channels
           * if locked dont allow the list to be altered
           * if not locked allow the list to be changed
           * if part locked allow users to add/remove channels to their own list but not remove the global ones
  * [Important] Limited server list (global limit on the total number of connections to a specific server/set of servers)
  * [Important] Banned server list
  * ~~[Must] Listen host~~
  * ~~[Must] Listen port~~
  * ~~[Extras] Backlog enable~~
  * ~~[Extras] Backlog max size~~
  * ~~user directory (not sure its needed, depend show you're going to implement users and dcc and things)~~
  * ~~[Extras] Default Password Algorithm~~ Not doing.
  * ~~[Extras] Allowed Password algorithm list~~ Not doing.

## Per Account Settings
  * ~~[Must] Login~~
  * ~~[Must] Password~~
  * [Extras] Logging enable
    * Log format
  * [Extras] Log list
  * ~~[Extras] Backlog enable~~
  * ~~[Extras] Backlog size~~
  * [Must] Offline version reply
  * [Must] Offline away reason (If existing reason is there maintain, or have setting)
  * [Extras] Offline nick
  * [Must] Online nick
  * ~~[Must] Server list~~
  * ~~[Must] Channel list (not needed if theres a perform)~~ Handled by performs
  * [Must] Auto (re)connect to server
  * [Important] Auto join channels on (re)connect
  * [Extras] Auto part channels on detatch (3 way, off, part on detatch, part on detatch + rejoin on attach)
  * ~~[Must] On (re)connect perform~~
  * [Must] Restore previous state on reconnect
  * ~~[Extras] On attatch perform~~
  * ~~[Extras] On detatch perform~~
  * [Important] Regain Offline nick
  * ~~[Important] Regain Online nick~~