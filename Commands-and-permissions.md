# Commands and permissions

Giving permissions has to be done with a permission management plugin like PermisionsEx, LuckPerms, GroupManager, etc. BetterSleeping has not the ability to set permissions. If you are not using a permissions plugin, the default permissions mentioned here will be used.

* Sleeping bypass and `/bs skip`
  * bettersleeping.bypass OR essentials.sleepingignored
  * No one has access to these permissions by default unless you are using an outdated BetterSleeping version (2.6.0 or earlier) or an outdated version of Essentials.
  * If someone should not be counted towards the sleep total, they should get this permission. These players will not be able to sleep. Sleeping bypass permissions prevent a user from sleeping and they will not be counted towards the total amount of required players. Players in a bypassed gamemode (see [config.yml](https://github.com/Nuytemans-Dieter/BetterSleeping/blob/master/src/main/resources/config.yml)) also have this permission
* `/bs reload`
  * bettersleeping.reload
  * OPs have access by default
  * This command reloads the configuration files without the need of a complete server restart
* `/bs help`
  * bettersleeping.help.user
  * By default, everyone can execute this command
  * This will give a list of all available commands that the user has access to
  * bettersleeping.help.admin
  * Shows the list of all commands this admin has access to, including the required permission nodes.
* `/bs status` or `/bs s`
  * bettersleeping.status
  * By default, all players can execute this command
  * It displays current sleeping information and a few sleeping players' names when applicable
* `/bs night` or `/bs n`
  * bettersleeping.night
  * By default, only OPs can execute this command (but the command has to be enabled first in config.yml!)
  * This command disables skipping the night for a custom time (again, see config.yml)