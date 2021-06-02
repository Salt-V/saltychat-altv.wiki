## Config.json
| Value | Type | Default | Description |
| --- | --- | --- | --- |
| ServerIdentifier | `string` | `CHANGEME` | Server identifier of the teamspeak server |
| SoundPack | `string` | `default` | Name of the used sound pack |
| IngameChannel | `uint` | `CHANGEME` | Id of the ingame channel |
| IngameChannelPassword | `string` | `CHANGEME` | Password for the ingame channel |
| SwissChannels | `uint[]` | `[]` | Array with the swiss channels |
| VoiceRanges | `float[]` | `[1f, 2f, 3f, 4f, 5f]` | Array with the available voice ranges. 2nd range is used as default |
| RadioTowers | `RadioTower[]` | `[]` | Array with the used radio towers |
| RequestTalkStates | `boolean` | `true` | `true` to enable talk states from the client, `false` to disable |
| RequestRadioTrafficStates | `boolean` | `false` | `true` to enable radio traffic states from the client, `false` to disable |
| MinimumPluginVersion | `string` | `2.2.2` | Minimum plugin version to connect to this server|
| MegaphoneRange | `float` | `200f` | Range for the megaphone |
| NamePattern | `string` | `{guid}` | Valid patterns: `{guid}` and `{serverid}` |
## RadioTower
| Value | Type | Default | Description |
| --- | --- | --- | --- |
| X | float | 0 | X of the radio tower |
| Y | float | 0 | Y of the radio tower |
| Z | float | 0 | Z of the radio tower |
| Range | float | 8000 | Range of the radio tower |