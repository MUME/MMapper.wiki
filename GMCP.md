The intention of GMCP is to allow "out of band" information to be sent from the MUD server to the client, or the client to the server. In this context "out of band" means "invisible to the player". The messages are enclosed with Telnet escape sequences, and as such clients (that support these sequences) accept these messages but do not display them directly on the screen.

# Supported Modules
* Core
* MMapper.GroupTell

## Supported Messages by Modules

### Core
* Sent by client:
   * Core.Hello
      * Sent on the initial connection
      * **Example:** `Core.Hello { "Client":"Mudlet", "Version": "3.0.0" }`
   * Core.Supports.Set
      * Sent with the supported modules of the client
      * **Example:** `Core.Supports.Set [ "MMapper.GroupTell 1" ]`
   * Core.Supports.Add
      * Sent to add a module
      * **Example:** `Core.Supports.Add [ "MMapper.GroupTell 1" ]`
   * Core.Supports.Remove
      * Sent to remove a module
      * **Example:** `Core.Supports.Remove [ "MMapper.GroupTell 1" ]`
* Sent by server:
   * Core.Goodbye
      * Sent before closing the connection
      * **Example:** `Core.Goodbye "Goodbye!"`
### MMapper
* Sent by server:
   * MMapper.GroupTell
      * Sent when a group tell is received
      * **Example:** `{ "name": "Gandalf", "text": "Gandalf tells you [GT] 'Fly, you fools!'" }`