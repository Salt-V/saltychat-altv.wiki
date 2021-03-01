# To voice resource
## SaltyChat:UseRadio
Starting or ending the radio transmission on the primary or secondary channel
```js
alt.emit("SaltyChat:UseRadio", primaryRadio, isSending)
```
| Parameter | Type | Description |
| --- | --- | --- |
| primaryRadio | `boolean` | `true` if primary radio is used, `false` if secondary radio is used |
| isSending | `boolean` | `true` if transmission started, `false` if transmission ended |
## SaltyChat:UseMegaphone
Starting or ending the usage of the megaphone
```js
alt.emit("SaltyChat:UseMegaphone", isSending)
```
| Parameter | Type | Description |
| --- | --- | --- |
| isSending | `boolean` | `true` if megaphone is used, `false` if usage stopped |
## SaltyChat:ToggleRange
Toggling the clients voice range
```js
alt.emit("SaltyChat:ToggleRange")
```
## SaltyChat:SetRadioVolume
Setting the volume of the clients radio
```js
alt.emit("SaltyChat:SetRadioVolume", volume)
```
| Parameter | Type | Description |
| --- | --- | --- |
| volume | `number` | Radio volume. Capped at 0.0 and 1.6 |
## SaltyChat:ToggleRadioSpeaker
Toggling the clients radio speaker
```js
alt.emit("SaltyChat:ToggleRadioSpeaker")
```
## SaltyChat:PlaySound
Playing a sound from the clients sound pack
```js
alt.emit("SaltyChat:PlaySound", fileName, loop, handle)
```
| Parameter | Type | Description |
| --- | --- | --- |
| fileName | `string` | Filename of the sound |
| loop | `boolean` | `true` to loop the sound, `false` to play once |
| handle | `string` | Handle for the playback. If not provided `fileName` is used |
## SaltyChat:StopSound
Stopping the playback of a sound
```js
alt.emit("SaltyChat:StopSound", handle)
```
| Parameter | Type | Description |
| --- | --- | --- |
| handle | `string` | Handle for the playback |

# From voice resource
## SaltyChat:RadioChanged
Informing the client that the radio changed
```js
alt.on("SaltyChat:RadioChanged", (radioChannel, isPrimary) => {})
```
| Parameter | Type | Description |
| --- | --- | --- |
| radioChannel | `string` | Name of the radio channel. `null` if channel has been left |
| isPrimary | `boolean` | `true` if it's the primary radio channel, `false` if it's the secondary |
## SaltyChat:StateChanged
Informing the client that the plugin states have changed
```js
alt.on("SaltyChat:StateChanged", (gameInstanceState, microphoneState, speakerState) => {})
```
| Parameter | Type | Description |
| --- | --- | --- |
| gameInstanceState | [GameInstanceState](https://github.com/deluvas1911/saltychat-altv/wiki/Models:-Client#gameinstancestate) | State of the plugins instance |
| microphoneState | [DeviceState](https://github.com/deluvas1911/saltychat-altv/wiki/Models:-Client#devicestate) | Device state of the microphone |
| speakerState | [DeviceState](https://github.com/deluvas1911/saltychat-altv/wiki/Models:-Client#devicestate) | Device state of the speaker |
## SaltyChat:VoiceRangeChanged
Informing the client that the voice range has changed
```js
alt.on("SaltyChat:VoiceRangeChanged", (newRange, newIndex) => {})
```
| Parameter | Type | Description |
| --- | --- | --- |
| newRange | `number` | Value of the new voice range in meters |
| newIndex | `number` | Index of the new range |