T O B
=====


**NAME**

|
| ``tobbot`` - bot in reverse bot!
|

**SYNOPSIS**

|
| ``tobbot <cmd> [key=val] [key==val]``
| ``tobbot -cvaw [init=mod1,mod2]``
| ``tobbot -d``
| ``tobbot -s``
|


**DESCRIPTION**


``TOB`` has all you need to program a unix cli program, such as disk perisistence for configuration files, event handler to handle the client/server connection, easy programming of your own commands, etc.

``TOB`` contains python3 code to program objects in a functional way. it provides an “clean namespace” Object class that only has dunder methods, so the namespace is not cluttered with method names. This makes storing and reading to/from json possible.

``TOBBOT`` is a python3 IRC bot, it can connect to IRC, fetch and display RSS feeds, take todo notes, keep a shopping list and log text. You can run it under systemd for 24/7 presence in a IRC channel.

``TOBBOT`` and ``TOB`` are Public Domain.

|

**INSTALL**


installation is done with pipx

|
| ``$ pipx install tobbot``
| ``$ pipx ensurepath``
|
| <new terminal>
|
| ``$ tobbot srv > tob.service``
| ``$ sudo mv tobbot.service /etc/systemd/system/``
| ``$ sudo systemctl enable tobbot --now``
|
| joins ``#tobbot`` on localhost
|

**USAGE**

use ``tobbot`` to control the program, default it does nothing

|
| ``$ tobbot``
| ``$``
|

see list of commands

|
| ``$ tobbot cmd``
| ``cfg,dpl,exp,imp,mre,nme,pwd,rem,res,rss,syn``
|


**CONFIGURATION**

irc

|
| ``$ tobbot cfg server=<server>``
| ``$ tobbot cfg channel=<channel>``
| ``$ tobbot cfg nick=<nick>``
|

sasl

|
| ``$ tobbot pwd <nsvnick> <nspass>``
| ``$ tobbot cfg password=<frompwd>``
|

rss

|
| ``$ tobbot rss <url>``
| ``$ tobbot dpl <url> <item1,item2>``
| ``$ tobbot rem <url>``
| ``$ tobbot nme <url> <name>``
|

opml

|
| ``$ tobbot exp``
| ``$ tobbot imp <filename>``
|


**COMMANDS**

|
| ``cfg`` - irc configuration
| ``cmd`` - commands
| ``dpl`` - sets display items
| ``exp`` - export opml (stdout)
| ``imp`` - import opml
| ``mre`` - display cached output
| ``pwd`` - sasl nickserv name/pass
| ``rem`` - removes a rss feed
| ``res`` - restore deleted feeds
| ``rss`` - add a feed
| ``syn`` - sync rss feeds
| ``ver`` - show version
|

**FILES**

|
| ``~/.tobbot``
| ``~/.local/bin/tobbot``
| ``~/.local/pipx/venvs/tobbot/*``
|

**AUTHOR**

|
| Bart Thate <``bthate@dds.nl``>
|

**COPYRIGHT**

|
| ``tobbot`` is Public Domain.
|
