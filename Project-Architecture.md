# Proposed Architecture

In both client and server, there should be a global `Channels` object available.  It is a simple dictionary of `channelName` to an instance of a `Channel` object.

`Channel` objects represent a public or private channel.  They are queried for their public or private status upon creation on the server.  If `channel.clients.length` is 0, then we can remove this channel from `Channels`.

The client can attempt to build up a list of channels, and the server can send a (paginated?) list of all active public channels to the client upon join.

`Client` stores things like:
  - nick
  - identified?
  - lastActive
  - color

When a user successfully joins a channel, `channel.clients.toJSON()` is sent to the user, along with a note of which client the server considers him to be (the server's `client.cid`).  The client then mirrors the server's `channel.clients` in this fashion.

`Channel` needs to be alterable by any server modules running upon it, so that they may store custom data in this object.  For example, `CodeServer` stores a snapshot and a list of operations, `DrawServer` stores a replay of the drawing operations.  `CodeServer` also wants to know the user's nickname and color, because it wants to append these to their cursors.  In this sense, it would seem smart not to duplicate any `Channels`, `Channel`, or `Client` objects unnecessarily and just transmit them once.

Thus, it seems like `Channels` should be a module of its own, responsible for the transmission of the current state that a client is interested in