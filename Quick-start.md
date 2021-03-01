# Server-side configuration
1. Open the `SaltyChat.AltV.sln` with Visual Studio or you're prefered C# ide
2. In the solution browser, expand `SaltyChat.Server` and open the file `Configuration.cs`
3. Adjust the settings as required
   * NamePattern supports the placeholders `{guid}` (random generated id) and `{serverid}` (Alt:V player id)

# Build the solution
**For more information how to set up Visual Studio and build the project look at the official [Salty Chat Wiki](https://github.com/saltminede/saltychat-docs/blob/master/installing-vs.md#installing-visual-studio)**
1. Publish the project `SaltyChat.Server` into the Resource directory
2. Copy the `resource` Resource into your altV servers resource folder and rename it
3. Add the renamed resource to your `server.cfg`

# Client-side configuration
1. Open the resource directory
2. Navigate to the directory `client`
3. Open the file `config.js` with your prefered editor
4. Adjust the settings as you want. For more information about the available options, see [client-side settings](https://github.com/deluvas1911/saltychat-altv/wiki/Models%3A-Client)

# Implementing SaltyChat in your gamemode
Add the event [SaltyChat:EnablePlayer](https://github.com/deluvas1911/saltychat-altv/wiki/Events:-Server#saltychatenableplayer) to your gamemode to enable SaltyChat for the designated player, e.g. after login, authenticiation or spawn.\
For more settings and how to handle different events (player death, radio, ...), take a look at the section [Events: Server](https://github.com/deluvas1911/saltychat-altv/wiki/Events:-Server).