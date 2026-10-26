# grandMA2 object properties

Properties of every grandMA2 object class in the object tree, keyed by the console class (the name the console reports, such as `TIMECONFIG`) with the name the object tree shows beside it. Names and value shapes were read from grandMA2 onPC 3.9.61.1 through the Lua property API (`gma.show.property`); shape is the kind of value seen (number, text, On/Off, Yes/No). No values from any particular station are listed. Classes with no properties are containers, listed at the end.

## 3D_ITEM (Item3D)

| Property | Value |
|---|---|
| `ID` | text |
| `Name` | text |
| `Pos. X` | number |
| `Pos. Y` | number |
| `Pos. Z` | number |
| `Scale X` | number |
| `Scale Y` | number |
| `Scale Z` | number |
| `Rot. X` | number |
| `Rot. Y` | number |
| `Rot. Z` | number |
| `Visible in 3D` | Yes/No |
| `Sunshade` | On/Off |
| `Follow Target` | On/Off |
| `Model` | text |

## 3D_MODEL (Model)

| Property | Value |
|---|---|
| `Name` | text |
| `Materials` | number |
| `Used` | number |
| `Model Key` | text |
| `Manufacturer` | text |
| `Device Name` | text |
| `Device Class` | text |
| `Author` | text |

## 3D_STAGE_MARKER_FOLDER (StageMarkerFolder)

| Property | Value |
|---|---|
| `ID` | text |
| `Name` | text |
| `Pos. X` | number |
| `Pos. Y` | number |
| `Pos. Z` | number |
| `Scale X` | number |
| `Scale Y` | number |
| `Scale Z` | number |
| `Rot. X` | number |
| `Rot. Y` | number |
| `Rot. Z` | number |
| `Visible in 3D` | Yes/No |
| `Sunshade` | On/Off |
| `Follow Target` | text |
| `Model` | text |

## CITP_NETWORK_CONFIG (CITPNetConfig)

| Property | Value |
|---|---|
| `Enabled` | text |

## DATA_ACN (ACNData)

| Property | Value |
|---|---|
| `Valid` | Yes/No |
| `Requested` | Yes/No |
| `Mode` | text |
| `Destination IP` | text |
| `LocalStart` | number |
| `Amount` | number |
| `sACN Universe` | number |
| `Priority` | number |
| `Protocol` | text |
| `TTL` | number |
| `Delay (ms)` | number |
| `Info` | text |

## DATA_ARTNET (ArtnetData)

| Property | Value |
|---|---|
| `Valid` | Yes/No |
| `Requested` | Yes/No |
| `Mode` | text |
| `Destination IP` | text |
| `LocalStart` | number |
| `Amount` | number |
| `Network` | number |
| `Subnet` | number |
| `Universe` | number |
| `Delay (ms)` | number |
| `Info` | text |

## DATA_KINET (KinetData)

| Property | Value |
|---|---|
| `Valid` | Yes/No |
| `LocalStart` | number |
| `Amount` | number |
| `ExternStart` | number |
| `IP Address` | text |
| `Info` | text |

## DMX_CHANNEL

| Property | Value |
|---|---|
| `Addr` | text |
| `Fixture` | text |
| `Fix Id` | text |
| `Cha Id` | text |
| `Attrib` | text |
| `Type` | text |
| `DMX Profile` | text |
| `Test output` | text |

## DMX_UNIVERSE (Universe)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `DMX In Merge` | text |
| `DMX PM Defaults` | text |
| `RDM` | On/Off |
| `RDM Devices` | number |
| `Requested` | On/Off |
| `Granted` | Yes/No |
| `Info` | text |

## EFFECT_POOL (EffectsPool)

| Property | Value |
|---|---|
| `Name` | text |

## EXEC

| Property | Value |
|---|---|
| `No.` | text |
| `Name` | text |

## FADE_PATH (FadePath)

| Property | Value |
|---|---|
| `Name` | text |
| `Info` | text |

## FILTER (Filter, World)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Included Preset Types` | text |
| `Info` | text |

## FORM (Form)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Info` | text |

## GEL (Gel)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Key` | number |
| `Color` | text |

## GEL_POOL (GelPool)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |

## GLOBAL_SETTINGS (Global)

| Property | Value |
|---|---|
| `Agenda` | text |
| `Wysiwyg` | text |
| `Force Login` | text |
| `RDM` | text |
| `Remotes` | text |
| `Telnet` | text |
| `MA-Net2 TTL` | number |
| `MA-Net2 DSCP` | text |
| `Selected Timecode Slot` | number |

## GROUP_POOL (GroupPool)

| Property | Value |
|---|---|
| `Name` | text |

## LOCAL_SETTINGS (Local)

| Property | Value |
|---|---|
| `Default Language` | text |
| `Network DMX if Alone` | On/Off |
| `Show Release Notes on Start` | text |
| `Flashing error LED, on wrong Faderposition` | On/Off |
| `Exec CLI` | On/Off |
| `Default Go, Goback, Pause CLI` | text |
| `Intensity Btn Background` | number |
| `Intensity Btn Highlight` | number |
| `Intensity Exec LED` | number |
| `Intensity Desk Lamp` | number |
| `Intensity 9 Inch` | number |
| `Intensity 15 Inch` | number |
| `Enable Touch1` | On/Off |
| `Enable Touch2` | On/Off |
| `Enable Touch3` | On/Off |
| `Enable Touch4` | On/Off |
| `Mouse Follows Touch` | text |
| `Desklock Background` | text |

## LUA_PLUGIN (Plugin)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `ExecuteOnLoad` | text |
| `Info` | text |

## MACRO_POOL (MacroPool)

| Property | Value |
|---|---|
| `Name` | text |

## MASTER (SpecialMaster)

| Property | Value |
|---|---|
| `Name` | text |
| `Value` | text |
| `Info` | text |

## MASTER_COLLECT (Masters)

| Property | Value |
|---|---|
| `Name` | text |

## MIDICONFIG (MidiConfig)

| Property | Value |
|---|---|
| `Channel MIDI In` | number |
| `Channel MIDI Out` | number |
| `MIDI Thru` | text |
| `MSC In Device` | number |
| `MSC In Group` | number |
| `MSC In Port` | number |
| `MSC In Mode` | text |
| `MSC In Exec` | text |
| `MSC In Command` | text |
| `MSC Out Device` | number |
| `MSC Out Group` | number |
| `MSC Out Port` | number |
| `MSC Out Mode` | text |
| `MSC Out Exec` | text |
| `MSC Out Command` | text |
| `Send Timecode` | text |
| `Send to` | text |

## PAGE (Page)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Info` | text |

## PAGE_POOL (ChannelPages, PagePool)

| Property | Value |
|---|---|
| `No.` | text |
| `Name` | text |

## PRESET_POOL_COLLECT (PresetPools)

| Property | Value |
|---|---|
| `Name` | text |

## PROTOCOL_ACN (sACN)

| Property | Value |
|---|---|
| `OutActive` | text |
| `InActive` | text |
| `Info` | text |

## PROTOCOL_ARTNET (Art-Net)

| Property | Value |
|---|---|
| `OutActive` | text |
| `InActive` | text |
| `MaxUnicast` | number |
| `Info` | text |

## PROTOCOL_ETC

| Property | Value |
|---|---|
| `Active` | text |
| `LocalStart` | number |
| `Amount` | number |
| `ExternStart` | number |
| `Groups` | number |
| `Priority` | number |
| `TTL` | number |
| `Info` | text |

## PROTOCOL_KINET (Kinet1)

| Property | Value |
|---|---|
| `OutActive` | text |
| `InActive` | text |
| `Info` | text |

## PROTOCOL_PATHPORT (Pathport)

| Property | Value |
|---|---|
| `Active` | text |
| `LocalStart` | number |
| `Amount` | number |
| `ExternStart` | number |
| `TTL` | number |
| `Info` | text |

## PROTOCOL_SHOWNET (Shownet)

| Property | Value |
|---|---|
| `Active` | text |
| `LocalStart` | number |
| `Amount` | number |
| `ExternStart` | number |
| `Priority` | number |
| `Info` | text |

## PSN_SYSTEM_COLLECT (TrackingSystems)

| Property | Value |
|---|---|
| `Enabled` | text |

## REMOTE_POOL_ANALOG (AnalogRemotes)

| Property | Value |
|---|---|
| `Enabled` | On/Off |
| `CLI` | text |

## REMOTE_POOL_DMX (DMXRemotes)

| Property | Value |
|---|---|
| `Enabled` | On/Off |
| `CLI` | text |

## REMOTE_POOL_MIDI (MidiRemotes)

| Property | Value |
|---|---|
| `Enabled` | On/Off |
| `CLI` | text |

## ROOT_START (Showfile)

| Property | Value |
|---|---|
| `Date` | text |
| `Info` | text |

## SEQUENCE_POOL (SequencePool)

| Property | Value |
|---|---|
| `Name` | text |

## SHOW_SETTINGS (Show)

| Property | Value |
|---|---|
| `Off` | text |
| `GoBack` | text |
| `Goto` | text |
| `GoFast` | text |
| `MIB Delay` | text |
| `MIB Fade` | text |
| `Startup` | text |
| `Xfade Reload` | text |
| `Timecode Record Single User` | text |
| `Kill with Off Time` | text |

## SOUND_CHANNEL (Soundchannel)

| Property | Value |
|---|---|
| `Name` | text |

## SUB_FORM (SubForm)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Color` | text |

## SUB_FORM_POINT (SubFormPoint)

| Property | Value |
|---|---|
| `No.` | number |
| `X` | number |
| `Y` | number |
| `Mode` | text |

## SURFACE (Surface)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Fader Config. CMD Wing` | text |
| `Fader Config. Fader Wing1` | text |
| `Fader Config. Fader Wing2` | text |
| `Fader Config. Wing 2` | text |
| `Fader Config. Wing 3` | text |
| `Fader Config. Wing 4` | text |
| `Disable PageBtns Wing 1` | text |
| `Disable PageBtns Wing 2` | text |
| `Disable PageBtns Wing 3` | text |
| `Disable PageBtns Wing 4` | text |
| `Screen Config. ExtMon 1` | number |
| `Screen Config. ExtMon 2` | number |
| `X Pos. Console` | number |
| `Y Pos. Console` | number |
| `X Pos. Wing 1` | number |
| `X Pos. Wing 2` | number |
| `X Pos. Wing 3` | number |
| `X Pos. Wing 4` | number |
| `Y Pos. Wing 1` | number |
| `Y Pos. Wing 2` | number |
| `Y Pos. Wing 3` | number |
| `Y Pos. Wing 4` | number |
| `X Pos. ExtMon 1` | number |
| `Y Pos. ExtMon 1` | number |
| `X Pos. ExtMon 2` | number |
| `Y Pos. ExtMon 2` | number |

## TIMECODE_STATUS

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Time` | text |
| `Sender IP` | text |
| `PreRoll` | number |
| `AfterRoll` | number |
| `Generator Start Time` | text |
| `Generator End Time` | text |
| `Generator Looped` | text |
| `Generator Time Unit` | text |
| `Info` | text |

## TIMECONFIG (TimeConfig)

| Property | Value |
|---|---|
| `Hour` | number |
| `Minute` | number |
| `Second` | number |
| `Day` | number |
| `Month` | number |
| `Year` | number |
| `Timezone` | number |
| `Longitude` | number |
| `Latitude` | number |
| `Regard Daylight Saving` | On/Off |
| `Start Day` | number |
| `Start Month` | number |
| `End Day` | number |
| `End Month` | number |
| `Shift Forward At` | text |
| `Shift Backward At` | text |
| `GPS` | text |
| `NTP Server IP` | text |

## TIMER (Timer)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Time` | text |
| `Timer Mode` | text |
| `When Restarting` | text |
| `Time Unit` | text |
| `Exec Trigger` | text |
| `Alert Type` | text |
| `Alert Range` | text |
| `Countdown Time` | number |
| `Alert Duration` | text |
| `Alert Command` | text |
| `Alert Text` | text |
| `Info` | text |

## USER_IMAGE (UserImage)

| Property | Value |
|---|---|
| `No.` | number |
| `Name` | text |
| `Image` | text |
| `Width` | number |
| `Height` | number |
| `Bytes` | number |
| `Info` | text |

## VIDEO_COMPOSITION (VideoComposition)

| Property | Value |
|---|---|
| `Name` | text |

## VIDEO_COMPOSITION_ANI_PARAM (VideoCompositionAniParam)

| Property | Value |
|---|---|
| `Time` | number |
| `PosX` | number |
| `PosY` | number |
| `Color` | text |
| `Flags` | number |
| `PosX_Scale` | number |
| `PosX_Attribute` | text |
| `PosX_Method` | text |
| `PosY_Scale` | number |
| `PosY_Attribute` | text |
| `PosY_Method` | text |
| `Time_Scale` | number |
| `Time_Attribute` | text |
| `Time_Method` | text |

## VIDEO_COMPOSITION_CONTAINER (VideoCompositionContainer)

| Property | Value |
|---|---|
| `Name` | text |

## VIDEO_COMPOSITION_TEXT (VideoCompositionText)

| Property | Value |
|---|---|
| `Name` | text |
| `Text` | text |
| `PosX` | number |
| `PosY` | number |
| `Color` | text |
| `Loop` | text |

## Containers without properties

- `3D_ITEMS` (Items3D)
- `3D_MODELS` (Models)
- `3D_OBJECTS` (Objects3D)
- `3D_RESOURCES` (Resource3D)
- `AGENDA_COLLECT` (Agendas)
- `DB_BACKGROUND_IMAGE`
- `DB_VIDEO_DATA`
- `DB_VIDEO_WARPER`
- `DMX_PROFILE_COLLECT` (DMX_Profiles)
- `DMX_SNAPSHOT_POOL` (DMXSnapshotPool)
- `DMX_UNIVERSE_COLLECT` (Universes)
- `EFFECT_POOL_COLLECT` (Effects)
- `FADE_PATH_POOL` (FadePaths)
- `FILTER_POOL` (Filters)
- `FIXTURE_LAYER_COLLECT` (Layers)
- `FIXTURE_TYPE_COLLECT` (FixtureTypes)
- `FLIGHT_RECORDING_COLLECT` (FlightRecordings)
- `FORM_POOL` (Forms)
- `GEL_POOL_COLLECT` (Gels)
- `GROUP_POOL_COLLECT` (Groups)
- `LAYOUT_POOL` (LayoutPool)
- `LAYOUT_POOL_COLLECT` (Layouts)
- `LUA_PLUGIN_COLLECT` (Plugins)
- `MACRO_POOL_COLLECT` (Macros)
- `MASTER_COLLECT_COLLECT` (MasterSections)
- `NDP_ROOT` (NDP_Root)
- `NETWORK_CONFIG` (NetConfig)
- `NETWORK_PROTOCOL_COLLECT` (DMX_Protocols)
- `PAGE_POOL_COLLECT` (ExecutorPages)
- `PRESET_POOL_COLLECT_COLLECT` (Presets)
- `PRESET_TYPE_COLLECT` (PresetTypes)
- `PROGRAMMER` (Programmer)
- `RDM_DATA` (RDM_Data)
- `RDM_FIXTURE_TYPE_COLLECT` (RDM_Fixture_Types)
- `RDM_UNIVERSE` (RDM_Universe)
- `RDM_UNIVERSE_COLLECT` (RDM_Universes)
- `REMOTE_POOL_COLLECT` (RemoteTypes)
- `SEQUENCE_POOL_COLLECT` (Sequences)
- `SETTINGS_COLLECT` (Settings)
- `SETUP` (EditSetup, LiveSetup)
- `SHORTCUT_DEFINITION` (ShortcutDefinition)
- `SONG_POOL` (Songs)
- `SOUND_SETTINGS` (Sound)
- `SURFACE_COLLECT` (SurfaceCollect)
- `TIMECODE_POOL` (Timecodes)
- `TIMECODE_STATUS_COLLECT` (TimecodeStatus)
- `TIMER_POOL` (Timers)
- `USER_COLLECT` (Users)
- `USER_IMAGE_POOL` (UserImagePool)
- `USER_PROFILE_COLLECT` (UserProfiles)
- `USER_STATION_COLLECT`
- `VIDEO_DATA_CONTAINER` (PixelMapperContainer)
- `VIDEO_PM_AREA_COLLECT` (PixelMapperAreaCollect)
- `VIDEO_PM_PANEL_TYPE_COLLECT` (PixelMapperPanelTypeCollect)
- `WORLD_POOL` (Worlds)
