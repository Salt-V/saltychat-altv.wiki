## Config.js
| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| radioRange | [RadioType](https://github.com/deluvas1911/saltychat-altv/wiki/Models:-Client#radiotype) | `RadioType.longRange` | Used range for radios. See [distributed radio](https://github.com/deluvas1911/saltychat-altv/wiki/Models:-Client#distributed-radio) for more information about the ranges. |
| enableRadioAnimation | `boolean` | `true` | `true` to enable radio animation, `false` to disable |
| enableLipSync | `boolean` | `true` | `true` to enable lip sync, `false` to disable |
| enableMuffling | `boolean` | `true` | `true` to enable muffling, `false` to disable |
| enableSignalStrength | `boolean` | `true` | `true` to enable signal strength, `false` to disable |
| enableRadioSound | `boolean` | `true` | `true` to enable radio sounds, `false` to disable |
| enableOverlay | `boolean` | `true` | `true` to enable NUI overlay, `false` to disable |
| overlayLanguage | `string` | `en` | Language which the NUI should use. Valid values: `de`, `en` and `fr` |
| overlayAddress | `string` | `ts.yourserver.com` | Address for your teamspeak server |
| automaticPlayerHealth | `boolean` | `true` | `true` to enable automatic health detection, `false` to disable |
## RadioType
| Value | Enum | Description |
| --- | --- | --- |
| 1 | none | Radio is disabled |
| 2 | shortRange | Range: 3 KM |
| 4 | longRange | Range: 8 KM |
| 8 | distributed | Wired connection with unlimited range. **Must** be used in combination with shortRange, longRange or ultraShortRange |
| 16 | ultraShortRange | Range: 1.6 KM |
```js
enum RadioType {
    none = 1,
    shortRange = 2,
    longRange = 4,
    distributed = 8,
    ultraShortRange = 16
}
```
### Distributed radio
Distributed radio can't be used as a standalone range. It must be combined with another range and requires at least 1 radio tower set in the config.\
To use distributed radio with longRange, use this config entry:
```js
Config.radioRange = RadioType.longRange | RadioType.distributed;
```
If you only want longRange you can use this entry:
```js
Config.radioRange = RadioType.longRange;
```
![Image explaining distributed and direct radio](https://media.discordapp.net/attachments/814804144275324929/816788026998784100/image0.jpg?width=720&height=470)
## DeviceState
| Value | Enum | Description |
| --- | --- | --- |
| 0 | Enabled | Device is enabled |
| 1 | Muted | Device is muted |
| 2 | Disabled | Device is disabled
```js
enum DeviceState {
    Enabled = 0,
    Muted = 1,
    Disabled = 2
}
```
## GameInstanceState
| Value | Enum | Description |
| --- | --- | --- |
| -1 | enabled | Plugin is waiting for init data |
| 0 | notConnected | Plugin is not connected to teamspeak |
| 1 | connected | Player is connected but not in the ingame channel |
| 2 | ingame | Player is currently ingame |
| 3 | inSwissChannel | Player is a swiss channel |
```js
enum GameInstanceState {
    notInitiated = -1,
    notConnected = 0,
    connected = 1,
    ingame = 2,
    inSwissChannel = 3
}
```