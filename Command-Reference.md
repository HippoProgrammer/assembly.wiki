# Command Reference
## Information Commands
No restrictions.

* `/info` - Provides basic technical information about the bot.

## Administration Commands
Restricted to users with `Administrator` permissions on a guild.

* `/admin [admin-role]` - Sets the 'administrator' role to the role provided as `admin-role`.
* `/user [user-role]` - Sets the 'user' role to the role provided as `user-role`.
* `/thread [thread-channel]` - Sets the 'thread' channel to the _forum_ channel provided as `thread-channel`.

## Queue Commands
Restricted to users with the 'user' role.

* `/fetch` - Manually fetches the proposal queue. _Not required in normal operation._
* `/queue ga show` - Shows the GA queue ephemerally to the current user.
* `/queue sc show` - Shows the SC queue ephemerally to the current user.

Restricted to users with the 'administrator' role.

* `/queue ga announce [ping]` - Sends the GA queue to the current channel, and if `ping` is `true`, pings the 'user' role.
* `/queue sc announce [ping]` - Sends the GA queue to the current channel, and if `ping` is `true`, pings the 'user' role.
