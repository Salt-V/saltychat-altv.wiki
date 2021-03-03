## Config.js
| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| radioRange | [RadioType](https://github.com/deluvas1911/saltychat-altv/wiki/Models:-Client#radiotype) | RadioType.longRange | Used range for radios. Can be combined with distributed |
| enableRadioAnimation | `boolean` | `true` | `true` to enable radio animation, `false` to disable |
| enableLipSync | `boolean` | `true` | `true` to enable lip sync, `false` to disable |
| enableMuffling | `boolean` | `true` | `true` to enable muffling, `false` to disable |
| enableSignalStrength | `boolean` | `true` | `true` to enable signal strength, `false` to disable |
| enableRadioSound | `boolean` | `true` | `true` to enable radio sounds, `false` to disable |
| enableOverlay | `boolean` | `true` | `true` to enable NUI overlay, `false` to disable |
| overlayLanguage | `string` | `en` | Language which the NUI should use. Valid values: `de` and `en` |
| overlayAddress | `string` | `ts.yourserver.com` | Address for your teamspeak server |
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