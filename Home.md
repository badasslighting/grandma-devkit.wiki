# grandma-devkit wiki

Welcome to the grandma-devkit wiki!

## Object trees

Browse them online at [map.badass.lighting](https://map.badass.lighting) (free Google sign-in), or [download the standalone page](https://github.com/badasslighting/grandma-devkit/releases/latest/download/grandma-object-trees.html) (one HTML file) to use offline.

- [MA2 object tree](#grandma2-object-tree)
- [MA3 object tree](#grandma3-object-tree)
- [MA2 properties](MA2-Properties), [MA3 properties](MA3-Properties) and [MA3 enums](MA3-Enums): every property of every class and the values it accepts

---

## grandMA2 object tree

Captured live over telnet from grandMA2 onPC with a blank show, so every pool item listed below ships with the software rather than coming from a show file. Run `cd /` then `list`, then `cd <index>` and `list` to go one level down. The index is the number beside each name, and it is the number used in `Root n.m` addresses.

The tree is 6 levels deep (`Root 39.1.1.17.1.1` is the Tools object in a user profile's stage view sheet settings). Every branch was crawled to the end, 133,000+ entries including 256 universes of 512 DMX slots each, so large fixed collections are shown as ranges such as `Universe 1..256`. In pools, the last number in an address is the pool item number (1 up to 9999), so pool items are not listed individually. Entries that only point back to an ancestor are left out.

### Top level (`Root`)

| Index | Name | Children | Contents |
|------:|------|:--------:|----------|
| 1 | Showfile | | Show info (date, info) |
| 2 | TimeConfig | | Clock, timezone, daylight saving, GPS and NTP settings |
| 3 | Settings | 6 | Global, Local, Show, Sound, MidiConfig, TimecodeStatus |
| 4 | DMX_Protocols | 6 | Art-Net, Pathport, sACN, Shownet, Kinet1 |
| 5 | NetConfig | | Network station items |
| 6 | CITPNetConfig | | CITPStation items |
| 7 | TrackingSystems | | |
| 8 | UserImagePool | | Pool of UserImage items |
| 9 | RDM_Data | 2 | RDM_Fixture_Types, RDM_Universes (RDM_Universe items) |
| 10 | LiveSetup | 6 | DMX_Profiles, PresetTypes, FixtureTypes, Layers, Universes, Objects3D |
| 11 | EditSetup | | |
| 13 | Macros | 1 | MacroPool |
| 14 | FlightRecordings | | |
| 15 | Plugins | | Pool of Plugin items |
| 16 | Gels | 22 | GelPool 1..22, the built-in gel libraries; each holds Gel items |
| 17 | Presets | 1 | PresetPools |
| 18 | Worlds | | Pool of World items |
| 19 | Filters | | Pool of Filter items |
| 20 | FadePaths | | Pool of FadePath items (built-in curves) |
| 21 | Programmer | | |
| 22 | Groups | 1 | GroupPool |
| 23 | Forms | | Pool of Form items (built-in effect forms), each with SubForm > SubFormPoint |
| 24 | Effects | 1 | EffectsPool |
| 25 | Sequences | 1 | SequencePool |
| 26 | Timers | | Pool of Timer items |
| 27 | MasterSections | 5 | Masters 1..5 (Masters 1 has 11 SpecialMaster objects, Masters 2 has 6) |
| 30 | ExecutorPages | 2 | PagePool 0 (the temp page) and PagePool 1 (the global pages) |
| 31 | ChannelPages | | |
| 33 | Songs | | |
| 34 | Agendas | | |
| 35 | Timecodes | | |
| 36 | RemoteTypes | 3 | AnalogRemotes, MidiRemotes, DMXRemotes |
| 37 | DMXSnapshotPool | | |
| 38 | Layouts | 1 | LayoutPool |
| 39 | UserProfiles | | UserProfile items; each holds the 26 settings objects listed below |
| 40 | Users | | Pool of user items |
| 41 | PixelMapperContainer | 5 | PixelMapperPanelTypeCollect, PixelMapperAreaCollect, VideoCompositionContainer (9 compositions) |
| 42 | NDP_Root | | |

Indices 12, 28, 29, 32 and 43+ are unused. The `(n)` counts in `list` output are slot counts, so a pool can report children while the show has no objects in it.

### Subtrees worth knowing

```
LiveSetup 10
  DMX_Profiles 1
  PresetTypes 2
  FixtureTypes 3
  Layers 4
  Universes 5               256 universes
    Universe n              512 DMX slots each (DMX 1..512)
  Objects3D 6
    Resource3D 1
    Models 2 > Model 1
    Items3D 3 > Item3D 1, StageMarkerFolder 2

Forms 23
  Form n > SubForm > SubFormPoint

MasterSections 27
  Masters 1 > SpecialMaster 1..11
  Masters 2 > SpecialMaster 1..6
  Masters 3..5

ExecutorPages 30
  PagePool 0 > Page 0        temp page
  PagePool 1 > Page 1        global pages

PixelMapperContainer 41
  VideoCompositionContainer 5
    VideoComposition n > VideoCompositionText 1 > VideoCompositionAniParam 1..n

UserProfiles 39 > UserProfile n
  UserSettings 1                     30 slots
    SheetSettings 1..6               Tools, LayerMask, Display
    Oops 8, ColorDialog 9 and 19, HwActivateSettings 11
    StageViewSettings 17 > SheetSettings
    CommandAtSettings 18, RunningPlaybacksDialog 20, ShaperDialog 21 and 26..28
    StatusPopupUserSettingsCollect 23   35 StatusPopupUserSettings
    AutocreateSettings 24, Gma3Settings 30
  Selection 2, BlindProgrammer 3, BlindSelection 4
  Displays 5                         View 1..8, each holding Widgets
  Views 6, MainViews 7               Widgets
  StoreDefaults 8                    General, Cuelist, Preset, Effect, Exec, Layout (LayoutElementDefaults 1..2)
  MatrixPool 9 > MAtricks 1
  ViewButtons 10                     ViewButtonPage 1..11
  Arrangements 13                    Move, Circle, Matrix2D
  LayerMask 14
  StoreSettings 15                   same six defaults as StoreDefaults
  Cameras 16                         Camera 1..12
  RenderingOptions 17, RemoteViews 19
  RemoteDisplays 20, RemoteMainViews 21
  PreviewProgrammer 22, PreviewSelection 23
  MaskPool 24                        Mask 1..6
  Views 26
```

---

## grandMA3 object tree

Captured live from grandMA3 onPC 2.5.1.0 on a fresh show, using Lua: `Root()` is the top object, `Root()[n]` is child number n, and `Addr()` gives the same path as dotted numbers (`Root()[14][14]` is `14.14`, the DataPools). Each object has `:Count()`, `:GetClass()` and `.name`. Slots can be empty, so `h[i]` may return nil: skip nil children when looping, as indices have gaps.

The tree is 16 levels deep. Every branch was crawled to the end (33,000+ objects, mostly UI definitions, menus, colours and the 524,288-address DMX table). Pools are not listed item by item: the last number in a pool address is the pool item number, and the counts below are slot capacities, not how many items exist.

### Top level (`Root()`)

| Index | Name | Children | Contents |
|------:|------|:--------:|----------|
| 1 | MessageCenter | | |
| 2 | StationSettings | 5 | TimeConfig, LocalSettings, DefaultDisplayPositionsCollect (Conventional, Web), DeskLightsCollect, DisplaySurfaces |
| 3 | Interfaces | | Network interface entries |
| 4 | KeyRegistry | 1 | Key |
| 5 | MAnetSocket | 2 | Sessions, HostTypes |
| 6 | Cloud | | |
| 8 | NDI | | |
| 9 | UsbNotifier | | USB device notifier entries |
| 10 | WebServer | | |
| 11 | VirtualKeys | 146 | VirtualKey n |
| 12 | HardwareConfigurations | 20 | Each has Hardkeys (256), LedDefinitions (105), EncoderDefinitions (44), FaderDefinitions, HardwareIoConnectors |
| 13 | KeyboardLayouts | 6 | KeyboardKey 1..55 each |
| 14 | ShowData | 26 | The show: see below |
| 15 | TimecodeSlots | 16 | TCSlot 1..16 |
| 16 | ColorTheme | 2 | ColorDefCollect (4 groups), ColorGroups (112) |
| 17 | Menus | 600 | Menu objects (ColorPickerBar, DBObjectBar, ExecutorBar, LayoutBar, PatchBar, PhaserBar and so on) |
| 18 | Addons | 1 | Addon 1 "Demo": ApiGeneral, ApiProgress, ApiMessageBox, ApiDMX, ApiPSN, ApiObject |
| 19 | GraphicsRoot | 4 | ShaderProgramCollect, TextureCollect (Textures, Fonts, ContentManager), MonitorCollect, PultCollect |
| 20 | Temp | 31 | Cmdlines, LogInterface, DriveCollect, SoundChannels, ProgLayers, Timezones (289), Midi and audio descriptions, ConvertTask, and more |
| 21 | Certificates | 2 | OverallDeviceCertificate, MainModuleCertificate |
| 22 | DeviceConfigurations | 2 | OutputStations, DMXProtocols |
| 23 | HardwareStatus | 2 | ExecutorKeyStatus, BatteryStatus |

Index 7 is unused.

### ShowData (`Root()[14]`)

| Index | Name | Children | Contents |
|------:|------|:--------:|----------|
| 1 | ShowSettings | 10 | DefaultPlaybackSettings, GlobalSettings, MidiSettings, SoundSettings, TimecodeStatuses, Variables, AddonVariables, ShowMetaData, ShowDeletedData, ScreenEncoder |
| 2 | MediaPools | 6 | GoboImages (1000), Symbols (6000), Images, MeshImagePool, Videos, Sounds |
| 3 | Scribbles | 1 | |
| 4 | Appearances | 6000 | Pool |
| 5 | Tags | 6000 | Pool |
| 6 | GelPools | 11 | GelPool 1..11, 1000 slots each |
| 7 | Meshes | 1000 | Pool |
| 8 | RDMData | 2 | RDMFixtureTypes, RDMPorts |
| 9 | Patch (LivePatch) | 15 | DmxCurves, AttributeDefinitions, Layers, Classes, PsrExtraData, FixtureTypes, Stages, UIChannels, RTChannels, IDTypes, DmxUniverses (1024), DmxAddresses (524288), FixtureTypesOverview, PatchFilter |
| 10 | Patch | | |
| 11 | PsrPatch | | |
| 12 | Output | | |
| 13 | Masters | 5 | MasterPoolSelected (11), MasterPoolGrand (15), MasterPoolSpeed (16), MasterPoolPlayback (50), MasterPoolTiming (50) |
| 14 | DataPools | 128 | Pool 1 "Default" and Pool 128 "Preview" (the others are empty slots) |
| 15 | DMXRoot | | |
| 16 | Agendas | | |
| 17 | Remotes | 3 | DCRemotes, MIDIRemotes, DmxRemotes |
| 18 | OSCBase | | OSCData lines |
| 19 | UserProfiles | | UserProfile items |
| 20 | Users | | User items |
| 21 | PlaybackTable | | |
| 22 | PSNProtocol | | |
| 23 | Materials | | |
| 24 | MVRxchange | | |
| 25 | MidiShowControl | | |
| 26 | WindowTypes | 85 | WindowType 1..85 |

### DataPools: a pool (`Root()[14][14][1]`)

Each pool holds the user-facing pools. The number is the child index and the count is the slot capacity.

| Index | Name | Slots | Notes |
|------:|------|------:|-------|
| 1 | Worlds | 1 | World "All" |
| 2 | Filters | 1000 | |
| 3 | GeneratorTypes | 2 | Bitmaps, Generators |
| 4 | Shapes | 1000 | |
| 5 | PresetPools | 25 | One Presets pool per preset type: 1 Dimmer, 2 Position, 3 Gobo, 4 Color, 5 Beam, 6 Focus, 7 Control, 8 Shapers, 9 Video, 21 Phaser, 22 to 25 All 2 to All 5 |
| 6 | Groups | 1000 | |
| 7 | Sequences | 6000 | |
| 8 | Plugins | 1000 | |
| 9 | Macros | 7000 | |
| 10 | Quickeys | | |
| 11 | MAtricks | 1000 | |
| 12 | Configurations | 32 | 18 built-in defaults (DefaultSequence, DefaultMacro, DefaultView, DefaultWorld, DefaultGroup, DefaultPreset, DefaultPlugin, DefaultUser, DefaultSound, DefaultScreenConfig, Default Timer, the five default master types, LOS and a copy), each with 175 settings |
| 13 | Pages | 9999 | Executor pages |
| 14 | Layouts | 1000 | |
| 15 | Timecodes | 1000 | |
| 16 | Timers | 1 | Timer "Stopwatch" |

### Notes

- Station-specific entries (network, session and station data, connected hardware, users and profiles) are left out on purpose; only their parent objects are listed.
