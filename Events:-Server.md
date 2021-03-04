# To voice resource
## SaltyChat:EnablePlayer
Enabling SaltyChat for the given player
```js
alt.emit("SaltyChat:EnablePlayer", player)
```
| Parameter | Type | Description |
| --- | --- | --- |
| player | `alt.Player / IPlayer` | Player which should get voice enabled |
## SaltyChat:SetPlayerAlive
Setting the given player as dead or alive
```js
alt.emit("SaltyChat:SetPlayerAlive", player, isAlive)
```
| Parameter | Type | Description |
| --- | --- | --- |
| player | `alt.Player / IPlayer` | Player which state should get changed |
| isAlive | `boolean` | `true` for alive, `false` for dead |
## SaltyChat:UpdateRadioTowers
Updating the used radio towers
```js
alt.emit("SaltyChat:UpdateRadioTowers", radioTowersStr)
```
| Parameter | Type | Description |
| --- | --- | --- |
| radioTowers | `string` | JSON string of a `Vector3` array of the new radio towers |
## SaltyChat:JoinRadioChannel
Enabling a radio channel for the given player
```js
alt.emit("SaltyChat:JoinRadioChannel", player, channelName, isPrimary)
```
| Parameter | Type | Description |
| --- | --- | --- |
| player | `alt.Player / IPlayer` | Player which should join the radio channel |
| channelName | `string` | Name of the radio channel |
| isPrimary | `boolean` | `true` for primary radio channel, `false` for secondary radio channel |
## SaltyChat:LeaveRadioChannel
Given player leaves the radio channel
```js
alt.emit("SaltyChat:LeaveRadioChannel", player, channelName)
```
| Parameter | Type | Description |
| --- | --- | --- |
| player | `alt.Player / IPlayer` | Player which should leave the radio channel |
| channelName | `string` | Name of the radio channel |
## SaltyChat:LeaveAllRadioChannel
Given player leaves all radio channels
```js
alt.emit("SaltyChat:LeaveAllRadioChannel", player)
```
| Parameter | Type | Description |
| --- | --- | --- |
| player | `alt.Player / IPlayer` | Player which should leave the radio channels |
## SaltyChat:StartCall
Starting a phone call between two players
```js
alt.emit("SaltyChat:StartCall", player1, player2)
```
| Parameter | Type | Description |
| --- | --- | --- |
| player1 | `alt.Player / IPlayer` | First participant of the call |
| player2 | `alt.Player / IPlayer` | Second participant of the call |
## SaltyChat:EndCall
Ending a phone call between two players
```js
alt.emit("SaltyChat:EndCall", player1, player2)
```
| Parameter | Type | Description |
| --- | --- | --- |
| player1 | `alt.Player / IPlayer` | First participant of the call |
| player2 | `alt.Player / IPlayer` | Second participant of the call |