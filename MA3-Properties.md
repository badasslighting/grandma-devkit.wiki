# grandMA3 object properties

Properties of every object class in the grandMA3 object tree (onPC 2.5.1.0), as listed by `PropertyName(i)` in Lua. Read one with `obj:Get("Name")`, set one with `Set <object> Property "Name" "Value"`. A property with an enum accepts the options on [MA3-Enums](MA3-Enums). See [Home](Home) for where each class sits in the tree.

## Common to nearly every class

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `IGNORENETWORK` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `STRUCTURELOCKED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `SYSTEMLOCKED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `LOCK` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INDEX` | UInt32 | yes |  |
| `COUNT` | UInt32 | yes |  |
| `NO` | UInt32 | yes |  |
| `NAME` | String |  |  |
| `NOTE` | String |  |  |
| `USEREXPANDED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FADERENABLED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `OWNED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDDEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `DEPENDENCYEXPORT` | String |  |  |
| `MEMORYFOOTPRINT` | Int64 |  |  |

## ActivationGroup

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ATTRIBCOUNT` | UInt32 | yes |  |
| `DEACTIVATIONGROUP` | Handle |  |  |

## ActivationGroups

Container with no properties of its own beyond the common ones. Its children are: [ActivationGroup](MA3-Properties#activationgroup).

## Addon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTHOR` | String | yes |  |
| `VERSION` | String | yes |  |
| `DATA8` | Custom |  |  |
| `DATAIP` | Custom |  |  |
| `DATA64` | Custom |  |  |
| `DATADOUBLE` | Custom |  |  |
| `DATASTRING` | Custom |  |  |

## Addons

Container with no properties of its own beyond the common ones. Its children are: [Addon](MA3-Properties#addon).

## AddonVariables

Container with no properties of its own beyond the common ones.

## Agendas

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `RUNNING` | Bool |  | [YesNo](MA3-Enums#yesno) |

## AllPoolButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `TEXTLEFTCORNER` | String |  |  |
| `OBJECTINDEX` | UInt32 | yes |  |

## AllPoolLayoutGrid

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `POOLCOLOR` | Handle |  |  |
| `SIZEX` | UInt8 |  | [PoolSizeFactor](MA3-Enums#poolsizefactor) |
| `SIZEY` | UInt8 |  | [PoolSizeFactor](MA3-Enums#poolsizefactor) |
| `SWIPEMENU` | String |  |  |
| `POOLOBJECT` | Handle | yes |  |
| `NOEMPTYNAMES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONICON` | Texture |  |  |
| `ONCLICK` | Action |  |  |
| `ONCHAR` | Action |  |  |
| `ONSWIPEMENU` | Action |  |  |
| `POOLSETTINGS` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `REACTTORECIPEEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEDYNAMICPOOLTYPES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FORCEMYPOOLCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HIDEDYNAMICFILTER` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EMBEDDEDINWINDOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BYPASSMOUSEACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |

## AllPoolTitleButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `MOVESTART` | Signal |  |  |
| `MOVE` | Signal |  |  |
| `MOVEEND` | Signal |  |  |
| `GESTURECLICK` | Signal |  |  |
| `TRACKEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRACKWORLD` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSELECTIONCOUNT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SETTINGS` | Handle |  |  |
| `SHOWADDITIONALINFO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ADDITIONALINFO` | String |  |  |
| `TEXTCOLORACTIVE` | Handle |  |  |
| `SHADOWCOLORACTIVE` | Handle |  |  |

## AllPoolWindow

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `WINDOWSETTINGS` | Handle |  |  |
| `WINDOWAPPEARANCE` | Handle |  |  |
| `WINDOWSCROLLPOSITIONS` | Handle |  |  |
| `EXTERNALSCROLLSOURCE` | Handle |  |  |
| `EDITENCODERBAR` | String |  |  |
| `CONTROLENCODERBAR` | String |  |  |
| `SUPPRESSENCODERBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SCROLLTARGET` | Handle |  |  |
| `REACTTOEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SMALLRESIZEAREA` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREVIEWMIXINCOLOR` | Handle |  |  |
| `EDITMIXINCOLOR` | Handle |  |  |
| `EDITMIXINNOTOWNERCOLOR` | Handle |  |  |
| `RESIZESTART` | Action |  |  |
| `RESIZEMOVE` | Action |  |  |
| `RESIZEEND` | Action |  |  |
| `MOVESTART` | Action |  |  |
| `MOVE` | Action |  |  |
| `MOVEEND` | Action |  |  |
| `CONTEXT` | Action |  |  |
| `GESTURECLICK` | Action |  |  |
| `UPDATEENCODERBAR` | Action |  |  |
| `POOLOBJECT` | Handle | yes |  |

## ApiDMX

Container with no properties of its own beyond the common ones.

## ApiGeneral

Container with no properties of its own beyond the common ones.

## ApiMessageBox

Container with no properties of its own beyond the common ones.

## ApiObject

Container with no properties of its own beyond the common ones.

## ApiProgress

Container with no properties of its own beyond the common ones.

## ApiPSN

Container with no properties of its own beyond the common ones.

## Appearance

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `APPEARANCE` | Handle |  |  |
| `COLOR` | Custom |  |  |
| `IMAGE` | Handle |  |  |
| `IMAGEMODE` | UInt8 |  | [ImageBackGroundMode](MA3-Enums#imagebackgroundmode) |
| `IMAGER` | UInt8 |  |  |
| `IMAGEG` | UInt8 |  |  |
| `IMAGEB` | UInt8 |  |  |
| `IMAGEALPHA` | UInt8 |  |  |
| `IMAGERGBA` | String |  |  |
| `BACKR` | UInt8 |  |  |
| `BACKG` | UInt8 |  |  |
| `BACKB` | UInt8 |  |  |
| `BACKALPHA` | UInt8 |  |  |
| `BACKRGBA` | String |  |  |
| `MEDIAFILENAME` | String |  |  |
| `IMAGEROTATION` | UInt8 |  | [ImageRotation](MA3-Enums#imagerotation) |
| `IMAGEMIRROR` | UInt8 |  | [ImageMirror](MA3-Enums#imagemirror) |
| `CREATEDBY` | UInt8 |  | [CreateBy](MA3-Enums#createby) |
| `IPX` | Int16 |  |  |
| `IPY` | Int16 |  |  |
| `IPW` | Int16 |  |  |
| `IPH` | Int16 |  |  |

## Appearances

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Art-Net-Data

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ENABLED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  | [ArtNetDataMode](MA3-Enums#artnetdatamode) |
| `DESTINATIONIP` | Custom |  |  |
| `SUBSCRIBEDNODES` | UInt16 | yes |  |
| `LOCALUNIVERSE` | UInt16 |  |  |
| `AMOUNT` | UInt16 |  |  |
| `NET` | UInt8 |  |  |
| `ART-NETSUB-NET` | UInt8 |  |  |
| `UNIVERSE` | UInt8 |  |  |
| `ART-NETABSOLUTE` | UInt16 |  |  |
| `PACKETDELAY` | Float |  |  |
| `MERGEMODE` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `INPUTPRIORITY` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `ENABLERDM` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Art-Net-Timecode

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ENABLED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  | [ArtNetTimecodeMode](MA3-Enums#artnettimecodemode) |
| `DESTINATIONIP` | Custom |  |  |
| `STREAMID` | UInt8 |  |  |
| `PACKETDELAY` | Float |  |  |
| `TIMECODESLOT` | UInt8 |  |  |

## ArtNet

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OUT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `IN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `INTERFACE` | String |  |  |
| `SETUPMODE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `OUTPUTDELAY` | UInt8 |  | [OutputDelay](MA3-Enums#outputdelay) |
| `PREFERREDIP` | Custom |  |  |
| `BROADCASTTHRESHOLD` | Int64 |  | [ArtNetBroadcastThreshold](MA3-Enums#artnetbroadcastthreshold) |
| `ARTPOLLRATE` | Int64Time |  |  |

## ArtNetDataCollect

Container with no properties of its own beyond the common ones. Its children are: [Art-Net-Data](MA3-Properties#art-net-data).

## ArtNetNodeCollect

Container with no properties of its own beyond the common ones.

## ArtNetTimecodeCollect

Container with no properties of its own beyond the common ones. Its children are: [Art-Net-Timecode](MA3-Properties#art-net-timecode).

## AtFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ATTRIBUTES` | Custom |  | [YesNo](MA3-Enums#yesno) |
| `ABSOLUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TIMING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTORESET` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FILTERREF` | Handle | yes |  |
| `DEFAULTFILTERREF` | Handle | yes |  |

## AtFilterSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `LINEHEIGHT` | Int16 |  | [ButtonHeight](MA3-Enums#buttonheight) |
| `SPLITPOS` | Int16 |  |  |

## Attribute

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `PRETTY` | String |  |  |
| `MAINATTRIBUTE` | Handle |  |  |
| `ACTIVATIONGROUP` | Handle |  |  |
| `FEATURE` | Handle |  |  |
| `SPECIAL` | UInt8 |  | [SpecialAttribute](MA3-Enums#specialattribute) |
| `SPECIALINDEX` | UInt8 |  |  |
| `PHYSICALUNIT` | UInt16 |  | [PhysicalUnit](MA3-Enums#physicalunit) |
| `GEOMETRYTYPE` | UInt8 |  | [GeometryType](MA3-Enums#geometrytype) |
| `COLOR` | Custom |  |  |
| `INTENSITY` | Float |  |  |
| `NATURALREADOUT` | Int8 |  | [ValueReadoutMode](MA3-Enums#valuereadoutmode) |
| `ENCODERRESOLUTION` | Int32 |  | [AttriebuteEncoderResolution](MA3-Enums#attriebuteencoderresolution) |
| `LOGCHANNELS` | UInt32 | yes |  |
| `CHANNELFUNCTIONS` | UInt32 | yes |  |
| `HIDE` | UInt8 |  | [Yes](MA3-Enums#yes) |
| `MIB` | UInt8 |  | [Disabled](MA3-Enums#disabled) |
| `ATTRIBUTEINDEX` | UInt32 | yes |  |
| `ATTRIBUTEINDEXOLD` | UInt32 | yes |  |

## AttributeDefinitions

Container with no properties of its own beyond the common ones. Its children are: [DeactivationGroups](MA3-Properties#deactivationgroups), [ActivationGroups](MA3-Properties#activationgroups), [FeatureGroups](MA3-Properties#featuregroups), [Attributes](MA3-Properties#attributes).

## Attributes

Container with no properties of its own beyond the common ones. Its children are: [Attribute](MA3-Properties#attribute).

## AudioInDescriptions

Container with no properties of its own beyond the common ones. Its children are: [AudioInDeviceDescription](MA3-Properties#audioindevicedescription).

## AudioInDeviceDescription

Container with no properties of its own beyond the common ones.

## AutoCreateSettings

Container with no properties of its own beyond the common ones.

## AutoLayout

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `DIRECTION` | UInt8 |  | [AutoLayoutScrollType](MA3-Enums#autolayoutscrolltype) |
| `GROUPEDCELLSCOUNT` | UInt32 |  | [CellGrouping](MA3-Enums#cellgrouping) |
| `SIDESIZE` | Int16 |  | [ALSideSizeSpecial](MA3-Enums#alsidesizespecial) |
| `MINCELLSIZE` | Int16 |  |  |
| `ONLYVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INVERTED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRYAVOIDZEROES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRYFITMAINIFCONTENTDRIVEN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRYFITINTOSECONDARY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATORSUPPORT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MODIFYTEXTURELAYOUT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHILDRENFILLPOLICY` | Int32 |  | [ChildrenFillPolicy](MA3-Enums#childrenfillpolicy) |

## Axis

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `MODEL` | Handle |  |  |
| `POSX` | FloatLength |  |  |
| `POSY` | FloatLength |  |  |
| `POSZ` | FloatLength |  |  |
| `ROTX` | Float |  |  |
| `ROTY` | Float |  |  |
| `ROTZ` | Float |  |  |
| `ROTDIRECT` | Custom |  |  |
| `GRIDAUTO` | UInt32 |  | [EC_AutoGrid](MA3-Enums#ec-autogrid) |
| `GRIDSWAPXY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDX` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `GRIDY` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `GRIDZ` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `MERGEGEOMETRIES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## Backdrop

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |
| `TEXTURERECT` | Custom | yes |  |
| `TEXTUREINDEX` | Int16 | yes |  |
| `BORDER` | 4Ints |  |  |
| `CLIENT` | 4Ints |  |  |
| `TYPE` | UInt8 |  | [BackdropPatchType](MA3-Enums#backdroppatchtype) |

## BandFader

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `KNOBTEXTURE` | Texture |  |  |
| `KNOBCOLOR` | Handle |  |  |
| `UPPERCOLOR` | Handle |  |  |
| `LOWERCOLOR` | Handle |  |  |
| `FADERLOCKED` | Handle |  |  |
| `LOWERPRESSEDCOLOR` | Handle |  |  |
| `SPEED` | Int8 |  | [EncoderResolutionType](MA3-Enums#encoderresolutiontype) |
| `RESOLUTION` | Int32 |  | [AttriebuteEncoderResolution](MA3-Enums#attriebuteencoderresolution) |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  | [EncoderGroupType](MA3-Enums#encodergrouptype) |
| `DIRECTION` | UInt8 |  | [ScrollType](MA3-Enums#scrolltype) |
| `AUTOCLOSEALLOWED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SETPLUS` | Action |  |  |
| `SETMINUS` | Action |  |  |
| `VALUE` | Double | yes |  |

## BaseItemButtons

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |

## BatteryStatus

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AVAILABLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `READY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RUNNING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACPOWEROK` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CHARGING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BATTERYFAULT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BATTVOLTAGE` | Float |  |  |
| `BATTPERCENTAGE` | Float |  |  |
| `WARNINGLEVEL` | UInt8 |  |  |

## BatteryStatusIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `ACTIVEICON` | Texture |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `INACTIVEICONCOLOR` | Handle |  |  |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOCALONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## Beam

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `MODEL` | Handle |  |  |
| `POSX` | FloatLength |  |  |
| `POSY` | FloatLength |  |  |
| `POSZ` | FloatLength |  |  |
| `ROTX` | Float |  |  |
| `ROTY` | Float |  |  |
| `ROTZ` | Float |  |  |
| `ROTDIRECT` | Custom |  |  |
| `GRIDAUTO` | UInt32 |  | [EC_AutoGrid](MA3-Enums#ec-autogrid) |
| `GRIDSWAPXY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDX` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `GRIDY` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `GRIDZ` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `MERGEGEOMETRIES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POWERCONSUMPTION` | Float |  |  |
| `LUMINOUSINTENSITY` | Float |  |  |
| `COLORTEMPERATURE` | Float |  |  |
| `BEAMANGLE` | Float |  |  |
| `BEAMRADIUS` | Float |  |  |
| `FIELDANGLE` | Float |  |  |
| `LAMPTYPE` | UInt8 |  | [LampType](MA3-Enums#lamptype) |
| `BEAMTYPE` | UInt8 |  | [BeamType](MA3-Enums#beamtype) |
| `RECTANGLERATIO` | Float |  |  |
| `THROWRATIO` | Float |  |  |
| `MULTIBEAMBLUR` | Float |  |  |
| `COLORRENDERINGINDEX` | UInt8 |  |  |
| `ISMAINBEAM` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `EMITTERSPECTRUM` | Handle |  |  |

## BitmapPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## BitmapPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Bitmaps

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## BlinkingFadeButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `TEXTLEFTCORNER` | String |  |  |
| `BLINKBACKCOLOR` | Handle |  |  |
| `MODE` | Int32 |  | [BlinkingButtonMode](MA3-Enums#blinkingbuttonmode) |

## Button

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |

## Camera

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `POSX` | FloatLength |  |  |
| `POSY` | FloatLength |  |  |
| `POSZ` | FloatLength |  |  |
| `NEAR` | FloatLength |  |  |
| `FAR` | FloatLength |  |  |
| `FOV` | Float |  |  |
| `PAN` | Float |  |  |
| `TILT` | Float |  |  |
| `ROLL` | Float |  |  |
| `ZOOM` | Float |  |  |
| `PIVOT` | Custom |  |  |
| `PIVOTDISTMIN` | FloatLength |  |  |
| `PIVOTDISTMAX` | FloatLength |  |  |
| `CAMERAMODE` | Int8 |  | [CameraMode](MA3-Enums#cameramode) |

## Cameras

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Certificate

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SIZE` | UInt32 | yes |  |
| `SERIALNUMBER` | String | yes |  |
| `HASH` | Custom | yes |  |
| `DATE` | String | yes |  |
| `DATA` | String |  |  |
| `ISOVERALLDEVICECERTIFICATE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `PARTOFOVERALLDEVCERT` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `CERTIFICATEFULLYRECEIVED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `CERTIFICATEISVERIFIED` | UInt8 | yes | [VerifyResult](MA3-Enums#verifyresult) |
| `CERTIFICATEISDUPLICATE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `DEVICEISCONNECTED` | Bool | yes | [YesNo](MA3-Enums#yesno) |

## Certificates

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SERIALNUMBER` | String | yes |  |
| `DATE` | String | yes |  |
| `WORLDSERVEREXPIRETIME` | Float | yes |  |

## ChannelFunction

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `ATTRIBUTE` | Handle |  |  |
| `DMXFROM` | UInt32 |  |  |
| `DMXTO` | UInt32 | yes |  |
| `DEFAULT` | UInt32 |  |  |
| `PHYSICALFROM` | Double |  |  |
| `PHYSICALTO` | Double |  |  |
| `REALFADE` | Float |  |  |
| `REALACCELERATION` | Float |  |  |
| `WHEEL` | Handle |  |  |
| `EMITTER` | Handle |  |  |
| `GAMUT` | Handle |  |  |
| `COLORSPACEDATA` | Handle |  |  |
| `PHYSICALCURVE` | Handle |  |  |
| `FILTER` | Handle |  |  |
| `DMXINVERT` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `ENCODERINVERT` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `IGNOREFOLLOW` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `ENCODERLOOP` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `MODEMASTER` | Handle |  |  |
| `MODEMASTERDIRECT` | Handle |  |  |
| `MODEMASTERDMXCHANNELDIRECT` | Handle |  |  |
| `MODEFROM` | UInt32 |  |  |
| `MODETO` | UInt32 |  |  |
| `ORIGINALATTRIBUTE` | String |  |  |
| `CUSTOMNAME` | String |  |  |

## ChannelSet

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `DMXFROM` | UInt32 |  |  |
| `DMXTO` | UInt32 | yes |  |
| `WHEELSLOTINDEX` | UInt32 |  | [None](MA3-Enums#none) |
| `PHYSICALFROM` | Double |  |  |
| `PHYSICALTO` | Double |  |  |
| `HASPHYSICAL` | UInt8 |  | [Yes](MA3-Enums#yes) |

## Class

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `USED` | UInt32 | yes |  |

## Classes

Container with no properties of its own beyond the common ones. Its children are: [Class](MA3-Properties#class).

## ClockWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `PIXELCOLOR` | RGBA8 |  |  |
| `CLOCKSOURCE` | UInt8 |  | [ClockSources](MA3-Enums#clocksources) |
| `TCSLOT` | UInt8 |  | NoName |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayClockFormat](MA3-Enums#timedisplayclockformat) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormatClockSource](MA3-Enums#frameformatclocksource) |
| `TIMEZONE` | Float |  |  |
| `TIMEZONESTR` | String |  |  |
| `TITLEPREFIX` | String |  |  |
| `TIMERINDEX` | UInt32 |  |  |
| `SHOWSECONDFRACTALS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SESSIONTIMESTYLE` | UInt8 |  | [SessionTimeStyle](MA3-Enums#sessiontimestyle) |
| `SESSIONTIMESTYLETZ` | UInt8 |  | [SessionTimeStyleTZ](MA3-Enums#sessiontimestyletz) |

## ClockWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## CloningWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `DEPENDENCIESALLOWED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GETENABLECLONE` | Bool | yes |  |
| `GETENABLEFILLUPLEFT` | Bool | yes |  |
| `GETENABLEFILLUPRIGHT` | Bool | yes |  |
| `GETENABLEUNIFYLEFT` | Bool | yes |  |
| `GETENABLEUNIFYRIGHT` | Bool | yes |  |
| `HASSEQUENCEFILTER` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASGROUPFILTER` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESETFILTER` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASWORLDFILTER` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASLAYOUTFILTER` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLSEQUENCEITEMS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLGROUPITEMS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLPRESETITEMS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLWORLDITEMS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLLAYOUTITEMS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Cloud

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `WORLDSERVER` | String |  |  |
| `WORLDSERVERSTATUS` | Bool | yes | [OnOff](MA3-Enums#onoff) |
| `VISIBLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## Cmdline

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DESTINATION` | Handle | yes |  |
| `USER` | Custom | yes |  |
| `PROFILE` | Custom | yes |  |
| `ACTION` | Action |  |  |
| `CLEARCMD` | Action |  |  |
| `REFRESHMETADATA` | Action |  |  |
| `DMXREADOUT` | UInt8 |  | [DMXReadoutMode](MA3-Enums#dmxreadoutmode) |
| `EDITOBJECT` | Handle | yes |  |
| `CMDTEXT` | String | yes |  |
| `LASTCOMMAND` | String | yes |  |
| `LASTCOMMANDEXECUTIONTIME` | UInt64 | yes |  |
| `LASTCOMMANDSENDTIME` | UInt64 | yes |  |
| `MAXSTEP` | UInt8 | yes |  |
| `ISFIXED` | Method |  |  |
| `GETSELECTEDOBJECT` | Method |  |  |

## CmdlineEdit

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `CURSORTEXTURE` | Texture |  |  |
| `ARROWRIGHT` | Texture |  |  |
| `ARROWLEFT` | Texture |  |  |
| `SELECTIONCOLOR` | Handle |  |  |
| `MESSAGECOLOR` | Handle |  |  |
| `SELECTIONBACKGROUNDTEXTURE` | Texture |  |  |
| `SCROLLBARHEIGHT` | Size |  |  |
| `PROPERTY` | String |  |  |
| `VKPLUGINNAME` | String |  |  |
| `VKTITLEHINT` | String |  |  |
| `POLICYONENTER` | Int32 |  | [PolicyOnEnter](MA3-Enums#policyonenter) |
| `TEXTCHANGEONENTER` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PROMPT` | String |  |  |
| `FILTER` | String |  |  |
| `EMPTYTEXT` | String |  |  |
| `MESSAGE` | String |  |  |
| `CONTENT` | String |  |  |
| `CONTENTBEFORECURSOR` | String | yes |  |
| `SELECTEDCONTENT` | String | yes |  |
| `FORCECURSOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LONGPRESSVK` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TARGET` | Handle |  |  |
| `HISTORYPROVIDER` | Handle |  |  |
| `EXECUTE` | Signal |  |  |
| `TEXTCHANGED` | Signal |  |  |
| `ONWRONGCHAR` | Signal |  |  |
| `SETTEXT` | Action |  |  |
| `ADDTEXT` | Action |  |  |
| `INSERTTEXT` | Action |  |  |
| `CLEAR` | Action |  |  |
| `SETPROMPT` | Action |  |  |
| `SHOWMESSAGE` | Action |  |  |
| `HIDEMESSAGE` | Action |  |  |
| `OPENVK` | Action |  |  |
| `SELECTALL` | Action |  |  |
| `SELECTRANGE` | Action |  |  |
| `DESELECT` | Action |  |  |
| `SETCURSORTOEND` | Action |  |  |
| `READONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `KEYREPEATENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `KEYBOARDICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `KEYBOARDICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MAXTEXTLENGTH` | UInt32 |  |  |
| `SHOWKEYBOARDBUTTON` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SECRET` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SETPROPERTYONLYONTEXTCHANGE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SETSENDTAB` | Method |  |  |

## Cmdlines

Container with no properties of its own beyond the common ones. Its children are: [Cmdline](MA3-Properties#cmdline).

## Color

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOGENERATED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `UNMATCHED` | UInt8 | yes | [YesNo](MA3-Enums#yesno) |
| `COLORDEFREF` | Handle |  |  |
| `RGBA` | RGBA8 |  |  |
| `VAL32` | UInt32 | yes |  |

## ColorDef

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOGENERATED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `UNMATCHED` | UInt8 | yes | [YesNo](MA3-Enums#yesno) |
| `RGBA` | RGBA8 |  |  |
| `USED` | UInt32 | yes |  |

## ColorDefCollect

Container with no properties of its own beyond the common ones. Its children are: [ColorDefGroup](MA3-Properties#colordefgroup).

## ColorDefGroup

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOGENERATED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `UNMATCHED` | UInt8 | yes | [YesNo](MA3-Enums#yesno) |

## ColorGroup

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOGENERATED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `UNMATCHED` | UInt8 | yes | [YesNo](MA3-Enums#yesno) |

## ColorGroups

Container with no properties of its own beyond the common ones. Its children are: [ColorGroup](MA3-Properties#colorgroup).

## ColorPickerSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `BRIGHTNESSOVERDRIVEMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `COLORMIXMODE` | UInt8 |  | [ColorMixMode](MA3-Enums#colormixmode) |
| `MODE` | UInt8 |  | [ColorPickerWindowMode](MA3-Enums#colorpickerwindowmode) |
| `COLORWHEELMODE` | UInt8 |  | [ColorWheelMode](MA3-Enums#colorwheelmode) |
| `LASTCOLORENCODERFUNCTION` | UInt8 |  | [ColorEncoderFunction](MA3-Enums#colorencoderfunction) |
| `LASTSELECTEDGEL` | Handle |  |  |

## ColorPickerSettingsCollect

Container with no properties of its own beyond the common ones.

## ColorSpaceCollect

Container with no properties of its own beyond the common ones.

## ColorTheme

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |

## CommandlineWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWCOMMANDLINEFIELD` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## CommandlineWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## CommandWingBarContainer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |

## ComponentLua

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `SYNTAXERROR` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `FULLPATH` | String | yes |  |
| `FILEEXISTS` | Bool | yes | [YesNo](MA3-Enums#yesno) |

## ComponentXML

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `PLACEHOLDER` | String |  |  |
| `WINDOWSETTINGS` | String |  |  |
| `WINDOWCONTEXT` | String |  |  |
| `TOGGLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SEARCHFOCUSALLOWED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BUDDYGROUPIDUNIQUE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CANPROVIDEUIGRIDSELECTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BUDDYGROUPID` | String |  |  |
| `AUTOCLOSEEXCEPTIONGROUPID` | String |  |  |
| `DISPLAYTYPEPREFERENCE` | UInt8 |  | [DisplayTypePreference](MA3-Enums#displaytypepreference) |
| `DEFAULTDISPLAY` | UInt32 |  | [DisplayNone](MA3-Enums#displaynone) |
| `SINGLETONDIALOGGROUP` | String |  |  |

## ConfigEntry

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYPRESS` | Token |  | [AssignmentButtonFunctions](MA3-Enums#assignmentbuttonfunctions) |
| `KEYUNPRESS` | Token |  | [AssignmentButtonUnpressFunctions](MA3-Enums#assignmentbuttonunpressfunctions) |
| `FADER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `FADERRANGELOW` | Int32 |  |  |
| `FADERRANGEHIGH` | Int32 |  |  |
| `ENCODER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `ENCODERRIGHT` | Token |  | [AssignmentButtonUnpressFunctions](MA3-Enums#assignmentbuttonunpressfunctions) |
| `ENCODERLEFT` | Token |  | [AssignmentButtonUnpressFunctions](MA3-Enums#assignmentbuttonunpressfunctions) |
| `KEYCOMMAND` | String |  |  |
| `KEYUNPRESSCOMMAND` | String |  |  |
| `KEYUNPRESSCOMBINED` | String |  |  |
| `ENCODERRIGHTCOMMAND` | String |  |  |
| `ENCODERLEFTCOMMAND` | String |  |  |
| `ENCODERRESOLUTIONFINE` | Int32 |  |  |
| `ENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `ENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYPRESS` | Token |  | [AssignmentButtonFunctions](MA3-Enums#assignmentbuttonfunctions) |
| `MAKEYUNPRESS` | Token |  | [AssignmentButtonUnpressFunctions](MA3-Enums#assignmentbuttonunpressfunctions) |
| `MAENCODER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `MAENCODERRIGHT` | Token |  | [AssignmentButtonUnpressFunctions](MA3-Enums#assignmentbuttonunpressfunctions) |
| `MAENCODERLEFT` | Token |  | [AssignmentButtonUnpressFunctions](MA3-Enums#assignmentbuttonunpressfunctions) |
| `MAKEYCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMBINED` | String |  |  |
| `MAENCODERRIGHTCOMMAND` | String |  |  |
| `MAENCODERLEFTCOMMAND` | String |  |  |
| `MAENCODERRESOLUTIONFINE` | Int32 |  |  |
| `MAENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `MAENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `COLUMN` | String | yes |  |
| `ROW` | String | yes |  |
| `WIDTH` | String | yes |  |
| `HEIGHT` | String | yes |  |
| `FALLBACK` | String | yes |  |

## Configuration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `WIDTH` | UInt8 |  | [ExecConfigWidth](MA3-Enums#execconfigwidth) |
| `HEIGHT` | UInt8 |  | [ExecConfigHeight](MA3-Enums#execconfigheight) |
| `EXECCONFIGTYPE` | UInt8 |  | [ExecConfigType](MA3-Enums#execconfigtype) |

## Configurations

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## ContentManager

Container with no properties of its own beyond the common ones.

## ContentSheetSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `SHOWMASKTOOLBAR` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `MASK1` | Handle |  |  |
| `MASK2` | Handle |  |  |
| `MASK3` | Handle |  |  |
| `MASK4` | Handle |  |  |
| `MASK5` | Handle |  |  |
| `MASK6` | Handle |  |  |
| `MASK7` | Handle |  |  |
| `MASK8` | Handle |  |  |
| `MASK9` | Handle |  |  |
| `MASK10` | Handle |  |  |
| `MASK11` | Handle |  |  |
| `MASK12` | Handle |  |  |
| `MASK13` | Handle |  |  |
| `MASK14` | Handle |  |  |
| `MASK15` | Handle |  |  |
| `MASK16` | Handle |  |  |
| `MASKLISTINDEX` | Int8 |  |  |
| `LINKCALLEDMASK` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `LINKSELECTEDMASK` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `MASKDISABLED` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `FIXEDTARGET` | Handle |  |  |
| `LINKTYPE` | UInt8 |  | [SequenceLinkType](MA3-Enums#sequencelinktype) |
| `SHOWSTEPS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SEQUENCEPLAYBACKSTATUS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SEQUENCESETTINGS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CUESETTINGS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CUETIMING` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MIBSETTINGS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PRESETTIMING` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `COMPRESSEDTIMING` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CMD` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOOPS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRACKSHEET` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `STEP` | UInt8 |  |  |
| `LINEHEIGHT` | UInt8 |  | [LineHeights](MA3-Enums#lineheights) |
| `READOUT` | Int8 |  | [ValueReadoutModeAuto](MA3-Enums#valuereadoutmodeauto) |
| `SPEED` | Int8 |  | [SpeedReadoutModeAuto](MA3-Enums#speedreadoutmodeauto) |
| `PRESETREADOUT` | Int8 |  | [PresetReadoutModeAuto](MA3-Enums#presetreadoutmodeauto) |
| `RECIPEPRESETREADOUT` | Int8 |  | [RecipePresetReadoutMode](MA3-Enums#recipepresetreadoutmode) |
| `CHANNELSETREADOUT` | UInt8 |  | [ChannelSetReadoutMode](MA3-Enums#channelsetreadoutmode) |
| `LAYER` | Int8 |  | [TrackLayerAuto](MA3-Enums#tracklayerauto) |
| `FEATURESORT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FIXTURESORT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLAYERTOOLBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSCROLL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEONLY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `COUNTDOWN` | UInt32 |  | [SequenceCountdown](MA3-Enums#sequencecountdown) |
| `SHOWRECIPES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWNOTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FEATUREGRAPHIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TESTCOMMAND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEPARTAPPEARANCE` | UInt32 |  | [CuePartAppearance](MA3-Enums#cuepartappearance) |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormatDefault](MA3-Enums#frameformatdefault) |
| `COLORMODE` | Int8 |  | [ColorDisplayModeAuto](MA3-Enums#colordisplaymodeauto) |
| `SPLITSIZE` | Int16 |  |  |
| `CONTENTSHEETCUEMODE` | UInt32 |  | [ContentSheetCueMode](MA3-Enums#contentsheetcuemode) |
| `SHOWTRACKED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FIXTURESELECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWPARTS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWMANUALCUESELECTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHEETMODE` | UInt32 |  | [SheetMode](MA3-Enums#sheetmode) |
| `SHOWNAMEFIELD` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWIDTYPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SORTMODE` | UInt32 |  | [FixtureSheetSortMode](MA3-Enums#fixturesheetsortmode) |
| `GROUPBYIDTYPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MANUALCUE` | Handle |  |  |
| `IDTYPE1` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE2` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE3` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE4` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE5` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE6` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE7` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE8` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE9` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE10` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE11` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE12` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEPARTAPPEARANCECONTENT` | UInt8 |  | [CuePartAppearanceContent](MA3-Enums#cuepartappearancecontent) |

## ContentSheetSettingsCollect

Container with no properties of its own beyond the common ones.

## ConvertTask

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SHOWFILENAME` | String |  |  |
| `STATUS` | UInt32 |  |  |
| `PSRSTATUS` | UInt32 |  | [PsrOperation](MA3-Enums#psroperation) |
| `PSRALLOWED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ISMVR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISMVRUSERLIBRARY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FILEMODE` | UInt8 |  | [PsrFileMode](MA3-Enums#psrfilemode) |
| `MVRFILECONTENTFILTERMASK` | UInt64 |  |  |
| `MVRFILTERMASKFIXTURES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MVRFILTERMASKGROUP` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MVRFILTERMASKSCENE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MVRFILTERMASKFOCUS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MVRFILTERMASKSUPPORTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MVRFILTERMASKTRUSSES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MVRFILTERMASKVIDEOSCREENS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MVRFILTERMASKPROJECTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ONRUNPREPARATION` | Action |  |  |
| `ONOPENPATCH` | Action |  |  |
| `ONRUNCONVERSION` | Action |  |  |
| `ONOPENIMPORT` | Action |  |  |
| `ONRUNIMPORT` | Action |  |  |
| `ONCLEANUP` | Action |  |  |
| `ONCLOSEPSR` | Action |  |  |

## CRIs

Container with no properties of its own beyond the common ones.

## Cue

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `RELEASE` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `ASSERT` | UInt32 |  | [CueAssert](MA3-Enums#cueassert) |
| `ALLOWDUPLICATES` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `TRIGTYPE` | UInt8 |  | [OffCueTrigger](MA3-Enums#offcuetrigger) |
| `TRIGTIME` | Int64Time |  |  |
| `TRIGSOUND` | UInt8 |  | [SoundValues](MA3-Enums#soundvalues) |
| `MIBPREFERENCE` | UInt8 |  | [MibPreferenceLevel](MA3-Enums#mibpreferencelevel) |
| `BREAK` | Handle |  |  |

## CueUpdates

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILTERMODE` | UInt8 |  | [ProgUpdateCueMode](MA3-Enums#progupdatecuemode) |
| `OBJECTLIST` | Custom | yes |  |
| `CHANGECOUNT` | UInt8 |  |  |

## DataPools

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## DBObjectGridColumnConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTCOLUMNS` | Custom |  |  |
| `ALLOWADDCONTENT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWADDNEWLINE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWMERGECHILDREN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `USERCHANGEDSORTING` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSINVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `INITIALWHITEFILTER` | UInt32 |  |  |
| `MOVECOLUMNS` | Method |  |  |

## DBObjectGridLine

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `VISIBLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SIZE` | Int16 |  |  |

## DCRemotes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ENABLED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FEEDBACKINPUT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## DeactivationGroup

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ACTGROUPSCOUNT` | UInt32 | yes |  |

## DeactivationGroups

Container with no properties of its own beyond the common ones. Its children are: [DeactivationGroup](MA3-Properties#deactivationgroup).

## DefaultDisplayPosition

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OPEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWCMDLINE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWMAINMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWENCODERBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVIEWBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSCROLLBUTTON` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWHEADLINE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISMAXIMIZED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWFEEDBACK` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWCOMMANDWINGBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TURNVIEWBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DIMENSION` | UInt8 |  |  |
| `VIEWBARSUBTRACTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `VIEWBARADDITION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `X` | Int16 |  |  |
| `Y` | Int16 |  |  |
| `W` | Int16 |  |  |
| `H` | Int16 |  |  |
| `MONITOR` | Int32 |  |  |
| `SCALERATIO` | Int32 |  |  |
| `WINGID` | UInt8 |  | [WingID](MA3-Enums#wingid) |

## DefaultDisplayPositions

Container with no properties of its own beyond the common ones. Its children are: [DefaultDisplayPosition](MA3-Properties#defaultdisplayposition).

## DefaultDisplayPositionsCollect

Container with no properties of its own beyond the common ones. Its children are: [DefaultDisplayPositions](MA3-Properties#defaultdisplaypositions).

## DefaultPlaybackSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MIBFADE` | Int64Time |  |  |
| `MIBDELAY` | Int64Time |  |  |
| `MIBTRANSITION` | UInt8 |  | [TransitionType](MA3-Enums#transitiontype) |
| `BEATSPERMEASURE` | UInt8 |  |  |
| `TIMINGGOTO` | Int64Time |  | [TimingMasterWithXAssert](MA3-Enums#timingmasterwithxassert) |
| `TIMINGGOBACK` | Int64Time |  | [TimingMasterWithXAssert](MA3-Enums#timingmasterwithxassert) |
| `TIMINGGOFAST` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `TIMINGGOBACKFAST` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |

## DeskLightsCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `LEDFEEDBACKDURATION` | UInt32 |  |  |

## DeskLightsSet

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MASTER` | Int32 |  |  |
| `LEDENCODER` | Int32 |  |  |
| `LEDFADER` | Int32 |  |  |
| `LEDEXEC` | Int32 |  |  |
| `LEDKEYBOARD` | Int32 |  |  |
| `LEDOTHER` | Int32 |  |  |
| `SCREENBIG` | Int32 |  |  |
| `SCREENLETTER` | Int32 |  |  |
| `SCREENSMALL` | Int32 |  |  |
| `SCREENEXTERNAL` | Int32 |  |  |
| `MASTERADDRESS` | Custom |  |  |
| `LEDENCODERADDRESS` | Custom |  |  |
| `LEDFADERADDRESS` | Custom |  |  |
| `LEDEXECADDRESS` | Custom |  |  |
| `LEDKEYBOARDADDRESS` | Custom |  |  |
| `LEDOTHERADDRESS` | Custom |  |  |
| `SCREENBIGADDRESS` | Custom |  |  |
| `SCREENLETTERADDRESS` | Custom |  |  |
| `SCREENSMALLADDRESS` | Custom |  |  |
| `SCREENEXTERNALADDRESS` | Custom |  |  |
| `DARKMODE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## DeviceConfigurations

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |

## Devices

Container with no properties of its own beyond the common ones. Its children are: [MouseCollect](MA3-Properties#mousecollect), [Keyboard](MA3-Properties#keyboard), [Touch](MA3-Properties#touch), [GestureManager](MA3-Properties#gesturemanager).

## DialogButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |

## DialogContainer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ACTIVECHILD` | String |  |  |
| `CHANGEACTIVE` | Action |  |  |

## Display

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `ICONIFIED` | Bool |  |  |
| `MONITOR` | Int32 |  |  |
| `VSYNC` | Int32 |  |  |
| `EDITENCODERBAR` | String |  |  |
| `CONTROLENCODERBAR` | String |  |  |
| `EXECUTECOMMANDLINE` | Action |  |  |
| `EXECUTECOMMANDLINEIFEMPTY` | Action |  |  |
| `DPI` | Int16 |  |  |
| `AUTOADJUSTDPI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWTOOLTIPSIGNAL` | Signal |  |  |
| `HIDETOOLTIPSIGNAL` | Signal |  |  |
| `SHOWTOOLTIPACTION` | Action |  |  |
| `SHOWPROGRESS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREVIEWBARACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HIDETOOLTIPACTION` | Action |  |  |
| `UPDATESCREEN` | Action |  |  |
| `SETDISPLAYSIZE` | Method |  |  |
| `RESTOREDISPLAY` | Method |  |  |
| `CASCADEDISPLAY` | Method |  |  |
| `SHOWHELPOVERLAY` | Method |  |  |
| `ISDISPLAYMAXIMIZED` | Method |  |  |
| `SCALERATIO` | Int32 |  | [DisplayScales](MA3-Enums#displayscales) |
| `WSREMOTECONNECTION` | Handle | yes |  |

## DisplayCollect

Container with no properties of its own beyond the common ones. Its children are: [Display](MA3-Properties#display).

## DisplaySurfaces

Container with no properties of its own beyond the common ones.

## DMX

Container with no properties of its own beyond the common ones.

## DMXAddress

Container with no properties of its own beyond the common ones.

## DmxAddresses

Container with no properties of its own beyond the common ones. Its children are: [DMXAddress](MA3-Properties#dmxaddress).

## DMXChannel

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `DMXBREAK` | Int32 |  | [DMXBreak](MA3-Enums#dmxbreak) |
| `COARSE` | Int32 |  | [PatchOffset](MA3-Enums#patchoffset) |
| `FINE` | Int32 |  | [PatchOffset](MA3-Enums#patchoffset) |
| `ULTRA` | Int32 |  | [PatchOffset](MA3-Enums#patchoffset) |
| `UBER` | Int32 |  | [PatchOffset](MA3-Enums#patchoffset) |
| `CALCALWAYS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VIRTUALRESOLUTION` | UInt8 |  | [DMXVirtualResolution](MA3-Enums#dmxvirtualresolution) |
| `DEFAULTCHANNELFUNCTION` | Handle |  |  |
| `DEFAULT` | UInt32 |  |  |
| `HIGHLIGHT` | UInt32 |  | [ValueNone](MA3-Enums#valuenone) |
| `LOWLIGHT` | UInt32 |  | [ValueNone](MA3-Enums#valuenone) |
| `GEOMETRY` | Handle |  |  |

## DMXChannels

Container with no properties of its own beyond the common ones. Its children are: [DMXChannel](MA3-Properties#dmxchannel).

## DmxCurve

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `CURVEMODE` | UInt8 |  | [DmxCurveModes](MA3-Enums#dmxcurvemodes) |
| `MINX` | UInt32 |  |  |
| `MINY` | UInt32 |  |  |
| `MAXX` | UInt32 |  |  |
| `MAXY` | UInt32 |  |  |
| `CURVEINDEX` | UInt32 | yes |  |
| `CURVEINDEXOLD` | UInt32 | yes |  |
| `USEFORVISUALIZATION` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## DmxCurvePoint

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `IN` | UInt32 |  |  |
| `OUT` | UInt32 |  |  |
| `ACCEL` | Int32 |  |  |
| `DECEL` | Int32 |  |  |

## DmxCurves

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `APPROXINVERTIBLECOUNT` | UInt32 | yes |  |
| `NOTINVERTIBLECOUNT` | UInt32 | yes |  |
| `CONFLICTSUMMARY` | String | yes |  |

## DMXMode

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TOTALFOOTPRINT` | Int32 | yes |  |
| `GEOMETRY` | Handle |  |  |
| `GEOMETRYDIRECT` | Handle |  |  |
| `DMXFOOTPRINT` | Custom | yes |  |
| `RDMPERSONALITYID` | String |  |  |
| `CONFLICTCOUNT` | UInt32 | yes |  |
| `CONFLICTSUMMARY` | String | yes |  |
| `USED` | UInt32 | yes |  |
| `XYZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XYZPOSSIBLE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `DIVEINTO` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BLADEMIRROR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BLADEPERPRISMBEAM` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FREQUENCY` | UInt8 |  | [ChannelFrequency](MA3-Enums#channelfrequency) |
| `DESCRIPTION` | String |  |  |

## DmxModeEditorSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |

## DMXModes

Container with no properties of its own beyond the common ones. Its children are: [DMXMode](MA3-Properties#dmxmode).

## DMXProtocols

Container with no properties of its own beyond the common ones. Its children are: [ArtNet](MA3-Properties#artnet), [sACN](MA3-Properties#sacn).

## DmxRemotes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ENABLED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FEEDBACKINPUT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## DMXRoot

Container with no properties of its own beyond the common ones.

## DMXSheetSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `AUTOCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `VIEWMODE` | UInt32 |  | [DmxSheetSettingsViewMode](MA3-Enums#dmxsheetsettingsviewmode) |
| `ADDRESS` | Custom |  |  |
| `ADDRESSMODE` | UInt32 |  | [DmxSheetSettingsAddressMode](MA3-Enums#dmxsheetsettingsaddressmode) |
| `SKIPPATCHED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `READOUT` | UInt8 |  | [DMXValueReadoutMode](MA3-Enums#dmxvaluereadoutmode) |
| `UNIVERSE` | UInt32 |  | [DmxSheetSettingsSelected](MA3-Enums#dmxsheetsettingsselected) |
| `AUTOCOLUMNSWIDTH` | Int16 |  |  |
| `LEVELBAR` | UInt32 |  | [DmxSheetSettingsLevelbar](MA3-Enums#dmxsheetsettingslevelbar) |
| `ONLYSELECTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TESTBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ATTRIBUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ID` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `VALUE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## DmxSheetSettingsCollect

Container with no properties of its own beyond the common ones.

## DmxUniverse

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `MERGEMODE` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `REQUEST` | UInt8 |  | [LicenseRequest](MA3-Enums#licenserequest) |
| `GRANTED` | UInt8 | yes | [YesNo](MA3-Enums#yesno) |
| `PORTOUT` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `PORTIN` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `PORTRDM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `COARSEPARAMS` | Int32 | yes |  |
| `USED` | UInt32 | yes |  |
| `PARKEDCOUNT` | UInt32 | yes |  |
| `TESTERCOUNT` | UInt32 | yes |  |
| `PATCHINFO` | Custom | yes |  |

## DmxUniverses

Container with no properties of its own beyond the common ones. Its children are: [DmxUniverse](MA3-Properties#dmxuniverse).

## Drive

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `PATH` | String | yes |  |
| `COMBINEDNAME` | String | yes |  |
| `DRIVETYPE` | UInt8 |  | [DriveType](MA3-Enums#drivetype) |
| `FREESPACE` | UInt64 | yes |  |
| `TOTALSPACE` | UInt64 | yes |  |
| `GETMBTOTALSPACE` | Method |  |  |
| `GETMBFREESPACE` | Method |  |  |
| `FREESPACESTR` | String | yes |  |

## DriveCollect

Container with no properties of its own beyond the common ones. Its children are: [Drive](MA3-Properties#drive).

## Element

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ASSIGNTYPE` | UInt8 | yes | [AssignType](MA3-Enums#assigntype) |
| `ID` | UInt32 | yes | [None](MA3-Enums#none) |
| `CID` | UInt32 | yes | [None](MA3-Enums#none) |
| `APPEARANCE` | String |  |  |
| `APPEARANCEROTATION` | UInt8 |  | [ImageRotation](MA3-Enums#imagerotation) |
| `MIRROR` | UInt8 |  | [ImageMirror](MA3-Enums#imagemirror) |
| `OBJECT` | Handle |  |  |
| `ACTION` | Token |  | [AssignmentButtonFunctionsGroup](MA3-Enums#assignmentbuttonfunctionsgroup) |
| `SELECTED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POSX` | Int16 |  |  |
| `POSY` | Int16 |  |  |
| `WIDTH` | Int16 |  |  |
| `HEIGHT` | Int16 |  |  |
| `VISIBILITYELEMENT` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYBAR` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYOBJECTNAME` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYID` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYCID` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYVALUE` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYICON` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYINDICATORBAR` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `VISIBILITYSELECTIONRELEVANCE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBILITYBORDER` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `BORDERSIZE` | Int16 |  |  |
| `BORDERCOLOR` | RGBA8 |  |  |
| `ISINWORLD` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SCRIBBLE` | Handle | yes |  |
| `OBJECTTEXTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `CUSTOMTEXTTEXT` | String |  |  |
| `CUSTOMTEXTCOLOR` | RGBA8 |  |  |
| `CUSTOMTEXTALIGNMENTH` | UInt8 |  | [LayoutElementAlignmentH](MA3-Enums#layoutelementalignmenth) |
| `CUSTOMTEXTALIGNMENTV` | UInt8 |  | [LayoutElementAlignmentV](MA3-Enums#layoutelementalignmentv) |
| `CUSTOMTEXTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `CUSTOMTEXTVERTICAL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PADDINGLEFT` | Int16 |  |  |
| `PADDINGRIGHT` | Int16 |  |  |
| `PADDINGTOP` | Int16 |  |  |
| `PADDINGBOTTOM` | Int16 |  |  |
| `FULLRESOLUTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IDTYPE` | Int64 | yes |  |
| `FIXTUREID` | UInt32 | yes |  |
| `RENDERSTYLE` | UInt8 |  | [Render Style](MA3-Enums#render-style) |

## Emitters

Container with no properties of its own beyond the common ones.

## Encoder

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INNEROBJECTTYPE` | UInt32 |  |  |
| `INNEROBJECT` | Handle |  |  |
| `OUTEROBJECTTYPE` | UInt32 |  |  |
| `OUTEROBJECT` | Handle |  |  |

## EncoderBank

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `COMMAND` | String |  |  |
| `SPECIALDIALOGTAB` | UInt8 |  | [SpecialWindowTab](MA3-Enums#specialwindowtab) |

## EncoderBankRadioButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `SELECTEDBACKCOLOR` | Handle |  |  |
| `SELECTEDTEXTCOLOR` | Handle |  |  |
| `EMPTYBACKCOLOR` | Handle |  |  |
| `EMPTYTEXTCOLOR` | Handle |  |  |
| `ITEMINDEX` | UInt32 | yes |  |
| `PINNEDICON` | Texture |  |  |
| `SELECTEDICON` | Texture |  |  |
| `DESELECTEDICON` | Texture |  |  |
| `SELECTEDICONCOLOR` | Handle |  |  |
| `PROGINDICATOR` | Texture |  |  |
| `PROGINDICATORBACKCOLOR` | Handle |  |  |

## EncoderBankSelector

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `TYPE` | UInt8 |  | [ScrollType](MA3-Enums#scrolltype) |
| `DISTANCE` | Int16 |  |  |
| `ITEMSIZE` | Int16 |  |  |
| `VISIBLEITEMCOUNT` | UInt32 |  |  |
| `ITEMTYPE` | String |  |  |
| `AVOIDSCROLL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROUNDED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORBARENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLEFTICON` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWNUMBER` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWRIGHTICON` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWADDITIONALINFO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLEFTSCRIBBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWRIGHTSCRIBBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWBLOCKS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SKIPTEXTIFICONEXISTS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ITEMINDIVIDUALCORNERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ITEMFILTER` | String |  |  |
| `ONSELECTEDITEM` | Signal |  |  |
| `SELECTEDBACKCOLOR` | Handle |  |  |
| `SELECTFIRST` | Action |  |  |
| `SELECTEDITEMIDX` | UInt32 | yes |  |
| `SELECTEDITEMVALUEI64` | Int64 | yes |  |
| `SELECTEDITEMVALUESTR` | String | yes |  |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SCROLLCHANGESSELECTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TARGET` | Handle |  |  |
| `USECOMMANDLINECLICK` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITENCODERBAR` | String |  |  |

## EncoderBar

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |

## EncoderBarPool

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## EncoderBarWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWGRANDMASTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FADEENCODER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWFUNCTIONSELECTOR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWENCODERLABEL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWUSERSETTINGS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWTOOLPOPUPS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWENCODERBANK` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLAYERTOOLBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSCREENENCODER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWTIMEBUTTONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSTEPBUTTONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWENCODERPAGESELECTOR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## EncoderBarWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## EncoderControl

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `ENCODERTYPE` | UInt8 |  | [EncoderType](MA3-Enums#encodertype) |
| `ENCODERRING` | UInt8 |  | [EncoderRing](MA3-Enums#encoderring) |
| `ROTATEICONCOLOR` | Handle |  |  |
| `DBGVALUEBACKCOLOR` | Handle |  |  |
| `DBGVALUETEXTCOLOR` | Handle |  |  |
| `ENCODERRESOLUTION` | Double |  |  |
| `CHECKFORSCREENENCODERS` | Bool |  |  |
| `CLI` | Bool |  |  |

## EncoderDefinition

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | UInt8 |  | [EncoderType](MA3-Enums#encodertype) |
| `EXECUTORINDEX` | UInt32 |  | [None](MA3-Enums#none) |
| `KEY` | Int32 |  | [VirtualKeyCode](MA3-Enums#virtualkeycode) |
| `RESOLUTION` | Int32 |  |  |
| `LINKED` | Int32 |  |  |
| `SPECIALEXECUTOR` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |

## EncoderDefinitions

Container with no properties of its own beyond the common ones. Its children are: [EncoderDefinition](MA3-Properties#encoderdefinition).

## EncoderLinkButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `SELECTIONCHANGED` | Signal |  |  |
| `DIRECTCOMMAND` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTQUOTATION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTWITHCOMMANDLINE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEMPTYSELECTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPREFIX` | String |  |  |
| `INTERNALROLE` | UInt8 |  | [Roles](MA3-Enums#roles) |
| `SELECTEDITEMIDX` | UInt32 | yes |  |
| `SELECTEDITEMVALUEI64` | Int64 | yes |  |
| `SELECTEDITEMVALUESTR` | String | yes |  |

## EncoderOverlayPlaceholder

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DISPLAYLEVEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEDINVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |

## EncoderPage

Container with no properties of its own beyond the common ones. Its children are: [Encoder](MA3-Properties#encoder).

## Environments

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ACTIVEENVIRONMENT` | UInt8 |  | [SelectedEnvironment](MA3-Enums#selectedenvironment) |

## ExecConfigPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## ExecConfigPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## ExecEditorSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `LASTTAB` | UInt8 |  | [ExecEditorTab](MA3-Enums#execeditortab) |

## Executor

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `KEYUNPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `FADER` | Token |  | [AssignmentFaderFunctions](MA3-Enums#assignmentfaderfunctions) |
| `FADERRANGELOW` | Int32 |  |  |
| `FADERRANGEHIGH` | Int32 |  |  |
| `ENCODER` | Token |  | [AssignmentFaderFunctions](MA3-Enums#assignmentfaderfunctions) |
| `ENCODERRIGHT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `ENCODERLEFT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `KEYCOMMAND` | String |  |  |
| `KEYUNPRESSCOMMAND` | String |  |  |
| `KEYUNPRESSCOMBINED` | String |  |  |
| `ENCODERRIGHTCOMMAND` | String |  |  |
| `ENCODERLEFTCOMMAND` | String |  |  |
| `ENCODERRESOLUTIONFINE` | Int32 |  |  |
| `ENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `ENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAKEYUNPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAENCODER` | Token |  | [AssignmentFaderFunctions](MA3-Enums#assignmentfaderfunctions) |
| `MAENCODERRIGHT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAENCODERLEFT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAKEYCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMBINED` | String |  |  |
| `MAENCODERRIGHTCOMMAND` | String |  |  |
| `MAENCODERLEFTCOMMAND` | String |  |  |
| `MAENCODERRESOLUTIONFINE` | Int32 |  |  |
| `MAENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `MAENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `PRIMARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `SECONDARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `EXEC` | Handle | yes |  |
| `WIDTH` | UInt8 |  |  |
| `HEIGHT` | UInt8 |  |  |
| `ISXKEY` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `FIX` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `OBJECT` | Handle |  |  |
| `EXECUTORCONFIGURATION` | Handle |  |  |
| `RENDERSTYLE` | UInt8 |  | [Render Style](MA3-Enums#render-style) |
| `TOTALPRIMARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `TOTALSECONDARYASSIGNMENTCHANGED` | UInt32 | yes |  |

## ExecutorDisplay

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `TITLETEXTURE` | Texture |  |  |
| `HIGHLIGHTEXTURE` | Texture |  |  |
| `EXECPROXY` | Handle | yes |  |

## ExecutorFixation

Container with no properties of its own beyond the common ones.

## ExecutorKeyStatus

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYSTATUS` | Custom |  | [YesNo](MA3-Enums#yesno) |
| `FADERSTATUS` | Custom |  | [YesNo](MA3-Enums#yesno) |
| `FADERERROR` | Custom |  | [YesNo](MA3-Enums#yesno) |
| `FADERVALUE` | Custom |  |  |

## ExecutorSection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `EXECROWCOUNT` | UInt32 | yes |  |
| `EXECCOLCOUNT` | UInt32 | yes |  |

## FaderDefinition

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `EXECUTORINDEX` | UInt32 |  | [None](MA3-Enums#none) |
| `SPECIALEXECUTOR` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |

## FaderDefinitions

Container with no properties of its own beyond the common ones. Its children are: [FaderDefinition](MA3-Properties#faderdefinition).

## FakeFilteredSheetSettingsFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MASKOBJECT` | Handle |  |  |
| `ENABLED` | UInt8 |  | [Yes](MA3-Enums#yes) |

## Feature

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ATTRIBCOUNT` | UInt32 | yes |  |
| `LOGCHANNELS` | String | yes |  |

## FeatureGroup

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `PRETTY` | String |  |  |
| `PRESETMODE` | UInt8 |  | [PresetModeWithoutDefault](MA3-Enums#presetmodewithoutdefault) |
| `INWORLD` | Bool | yes | [YesNo](MA3-Enums#yesno) |

## FeatureGroups

Container with no properties of its own beyond the common ones. Its children are: [FeatureGroup](MA3-Properties#featuregroup).

## File

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OBJECTNAME` | String |  |  |
| `FILENAME` | String |  |  |
| `FILESIZE` | UInt64 | yes |  |
| `DATEMODIFIED` | String | yes |  |
| `PATH` | String |  |  |

## Filter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |
| `ATTRIBUTES` | Custom |  | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 | yes |  |
| `SELECTION` | UInt8 |  | [StrictNormalMode](MA3-Enums#strictnormalmode) |
| `HASACTIVEATTRIBUTEFILTER` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ABSOLUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TIMING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `HASDYNAMICFILTERRULES` | Bool | yes | [YesNo](MA3-Enums#yesno) |

## FilteredSheetSettingsFilterCollect

Container with no properties of its own beyond the common ones. Its children are: [FakeFilteredSheetSettingsFilter](MA3-Properties#fakefilteredsheetsettingsfilter).

## FilterPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [FilterAction](MA3-Enums#filteraction) |

## FilterPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## FilterRuleAndCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |

## FilterRuleAttributes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `INVERT` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `APPLYTOFIXTURES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `APPLYTOATTRIBUTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ATTRIBUTES` | Custom |  |  |

## FilterRuleChanged

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `INVERT` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `APPLYTOFIXTURES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `APPLYTOATTRIBUTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## FilterRuleCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FTFIXTURE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTCHANNEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTGENERIC` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTMARKER` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTID3PROP` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTID4PROP` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTID5PROP` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTID6PROP` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTID7PROP` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FTID8PROP` | Bool |  | [YesNo](MA3-Enums#yesno) |

## FilterRuleParked

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `INVERT` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `APPLYTOFIXTURES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `APPLYTOATTRIBUTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## FilterRuleProgrammer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `INVERT` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `APPLYTOFIXTURES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `APPLYTOATTRIBUTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## FilterRuleSelection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `INVERT` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `APPLYTOFIXTURES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `APPLYTOATTRIBUTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IFEMPTY` | UInt32 |  | [Ignore](MA3-Enums#ignore) |

## Filters

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Fixture

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `OLDSUBFIXTUREINDEX` | UInt32 |  |  |
| `SUBFIXTUREINDEX` | UInt32 | yes |  |
| `APPEARANCE` | Handle |  |  |
| `FIXTURE` | Handle | yes |  |
| `STAGE` | Handle | yes |  |
| `OFFSETPAN` | Double |  | [FixtureOffsets](MA3-Enums#fixtureoffsets) |
| `OFFSETTILT` | Double |  | [FixtureOffsets](MA3-Enums#fixtureoffsets) |
| `PARAMETERCOUNTVIOLATION` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `SUBFXITURECOUNTVIOLATION` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `CONFLITEDPATCH` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `FIXTURETYPE` | Handle |  |  |
| `MODE` | Handle |  |  |
| `MODEDIRECT` | Handle |  |  |
| `FID` | UInt32 |  | [FixtureIdEnum](MA3-Enums#fixtureidenum) |
| `IDTYPE` | UInt32 |  |  |
| `CID` | UInt32 |  | [CustomIdEnum](MA3-Enums#customidenum) |
| `PATCH` | Custom |  |  |
| `LAYER` | Handle |  |  |
| `CLASS` | Handle |  |  |
| `BREAK1` | Custom |  |  |
| `BREAK2` | Custom |  |  |
| `BREAK3` | Custom |  |  |
| `BREAK4` | Custom |  |  |
| `BREAK5` | Custom |  |  |
| `BREAK6` | Custom |  |  |
| `BREAK7` | Custom |  |  |
| `BREAK8` | Custom |  |  |
| `DMXINVERTPAN` | UInt32 |  | [FixtureInvert](MA3-Enums#fixtureinvert) |
| `DMXINVERTTILT` | UInt32 |  | [FixtureInvert](MA3-Enums#fixtureinvert) |
| `INVERT3DPAN` | UInt32 |  | [FixtureInvert](MA3-Enums#fixtureinvert) |
| `INVERT3DTILT` | UInt32 |  | [FixtureInvert](MA3-Enums#fixtureinvert) |
| `ENCINVERTPAN` | UInt32 |  | [FixtureInvert](MA3-Enums#fixtureinvert) |
| `ENCINVERTTILT` | UInt32 |  | [FixtureInvert](MA3-Enums#fixtureinvert) |
| `POSX` | DoubleLength |  |  |
| `POSY` | DoubleLength |  |  |
| `POSZ` | DoubleLength |  |  |
| `ROTX` | DoubleAngleDegree |  |  |
| `ROTY` | DoubleAngleDegree |  |  |
| `ROTZ` | DoubleAngleDegree |  |  |
| `SCALEX` | Float |  |  |
| `SCALEY` | Float |  |  |
| `SCALEZ` | Float |  |  |
| `ROTDIRECT` | Custom |  |  |
| `GELCOLOR` | Custom |  |  |
| `GEL` | Handle |  |  |
| `BEAMANGLE` | Float |  |  |
| `SHAPERPOV` | Float |  |  |
| `SHADOWQUALITY` | UInt32 |  | [ShadowMapQuality](MA3-Enums#shadowmapquality) |
| `CASTSHADOW` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `MESHMIRRORX` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `FOLLOWTARGET` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `SELECTABLE3D` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `VISIBLE3D` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `MIB` | UInt32 |  | [Disabled](MA3-Enums#disabled) |
| `TARGETSPACE` | Handle |  |  |
| `MOVEMENTSPACE` | Handle |  |  |
| `MASTERREACT` | UInt8 |  | [MasterReaction](MA3-Enums#masterreaction) |
| `P1X` | Float |  |  |
| `P1Y` | Float |  |  |
| `P1Z` | Float |  |  |
| `P1PAN` | Int32 |  |  |
| `P1TILT` | Int32 |  |  |
| `P2X` | Float |  |  |
| `P2Y` | Float |  |  |
| `P2Z` | Float |  |  |
| `P2PAN` | Int32 |  |  |
| `P2TILT` | Int32 |  |  |
| `P3X` | Float |  |  |
| `P3Y` | Float |  |  |
| `P3Z` | Float |  |  |
| `P3PAN` | Int32 |  |  |
| `P3TILT` | Int32 |  |  |
| `P4X` | Float |  |  |
| `P4Y` | Float |  |  |
| `P4Z` | Float |  |  |
| `P4PAN` | Int32 |  |  |
| `P4TILT` | Int32 |  |  |
| `CHANNELRTCOUNT` | UInt32 | yes |  |
| `ISMULTIPATCH` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `MULTIPATCHMAIN` | Custom | yes |  |
| `MULTIPATCHCOUNT` | UInt32 | yes |  |
| `GRIDROTX` | UInt32 |  | [GridMatrixRotation](MA3-Enums#gridmatrixrotation) |
| `GRIDROTY` | UInt32 |  | [GridMatrixRotation](MA3-Enums#gridmatrixrotation) |
| `GRIDROTZ` | UInt32 |  | [GridMatrixRotation](MA3-Enums#gridmatrixrotation) |
| `GRIDINVX` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `GRIDINVY` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `GRIDINVZ` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `MATERIALOVERWRITE` | Handle |  |  |

## FixtureChannelGridColumnConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTCOLUMNS` | Custom |  |  |
| `ALLOWADDCONTENT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWADDNEWLINE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWMERGECHILDREN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `USERCHANGEDSORTING` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSINVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `INITIALWHITEFILTER` | UInt32 |  |  |
| `MOVECOLUMNS` | Method |  |  |

## FixtureEditorSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `SHOWCHANNELS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SPLITSIZE` | Int16 |  |  |

## FixtureLayer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `USED` | UInt32 | yes |  |

## Fixtures

Container with no properties of its own beyond the common ones. Its children are: [Fixture](MA3-Properties#fixture).

## FixtureSheetColumnAttributeFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INCLUSIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## FixtureSheetGridCell

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTCELLALTBACKCOLOR` | Handle |  |  |
| `FIXEDBACKCOLOR` | Handle |  |  |
| `FIXEDTEXTCOLOR` | Handle |  |  |
| `HEADERBACKCOLOR` | Handle |  |  |
| `HEADERALTBACKCOLOR` | Handle |  |  |
| `HEADERTEXTCOLOR` | Handle |  |  |
| `SELECTEDBACKCOLOR` | Handle |  |  |
| `SELECTEDTEXTCOLOR` | Handle |  |  |
| `NOCELLBACKCOLOR` | Handle |  |  |
| `READONLYBACKCOLOR` | Handle |  |  |
| `READONLYALTBACKCOLOR` | Handle |  |  |
| `READONLYTEXTCOLOR` | Handle |  |  |
| `DEFAULTVALUECOLOR` | Handle |  |  |
| `DISABLEDCOLOR` | Handle |  |  |
| `FILTERACTIVECOLOR` | Handle |  |  |
| `WEAKALTERNATIONINHEADER` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `WEAKALTERNATIONINDATA` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATOR` | Texture |  |  |
| `INDICATORBACK` | Texture |  |  |
| `INDICATORFRAME` | Texture |  |  |
| `INDICATORBACKCOLOR` | Handle |  |  |
| `MAXINDICATORSIZE` | Int16 |  |  |

## FixtureSheetGridData

Container with no properties of its own beyond the common ones.

## FixtureSheetRowFilter

Container with no properties of its own beyond the common ones.

## FixtureSheetSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `SHOWMASKTOOLBAR` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `MASK1` | Handle |  |  |
| `MASK2` | Handle |  |  |
| `MASK3` | Handle |  |  |
| `MASK4` | Handle |  |  |
| `MASK5` | Handle |  |  |
| `MASK6` | Handle |  |  |
| `MASK7` | Handle |  |  |
| `MASK8` | Handle |  |  |
| `MASK9` | Handle |  |  |
| `MASK10` | Handle |  |  |
| `MASK11` | Handle |  |  |
| `MASK12` | Handle |  |  |
| `MASK13` | Handle |  |  |
| `MASK14` | Handle |  |  |
| `MASK15` | Handle |  |  |
| `MASK16` | Handle |  |  |
| `MASKLISTINDEX` | Int8 |  |  |
| `LINKCALLEDMASK` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `LINKSELECTEDMASK` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `MASKDISABLED` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `SORTMODE` | UInt32 |  | [FixtureSheetSortMode](MA3-Enums#fixturesheetsortmode) |
| `GROUPBYIDTYPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STEP` | UInt8 |  |  |
| `READOUT` | Int8 |  | [ValueReadoutModeAuto](MA3-Enums#valuereadoutmodeauto) |
| `SPEED` | Int8 |  | [SpeedReadoutModeAuto](MA3-Enums#speedreadoutmodeauto) |
| `PRESETREADOUT` | Int8 |  | [PresetReadoutModeAuto](MA3-Enums#presetreadoutmodeauto) |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormatDefault](MA3-Enums#frameformatdefault) |
| `CHANNELSETREADOUT` | UInt8 |  | [ChannelSetReadoutMode](MA3-Enums#channelsetreadoutmode) |
| `COLORMODE` | Int8 |  | [ColorDisplayModeAuto](MA3-Enums#colordisplaymodeauto) |
| `LAYER` | Int8 |  | [ProgLayerAuto](MA3-Enums#proglayerauto) |
| `SHEETMODE` | UInt32 |  | [SheetMode](MA3-Enums#sheetmode) |
| `FEATURESORT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FIXTURESORT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLAYERTOOLBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FIXTUREAPPEARANCE` | UInt32 |  | [FixtureAppearanceMode](MA3-Enums#fixtureappearancemode) |
| `FIXTUREGRAPHIC` | UInt32 |  | [FixtureGraphicMode](MA3-Enums#fixturegraphicmode) |
| `FIXTUREGRAPHICSOURCE` | UInt32 |  | [FixturGraphicSource](MA3-Enums#fixturgraphicsource) |
| `FEATUREGRAPHIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWNAMEFIELD` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWIDTYPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `HIDESUBFIXTURES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## FixtureSheetSettingsCollect

Container with no properties of its own beyond the common ones.

## FixtureType

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `APPEARANCE` | Handle |  |  |
| `COLOR` | Custom |  |  |
| `IMAGE` | Handle |  |  |
| `IMAGEMODE` | UInt8 |  | [ImageBackGroundMode](MA3-Enums#imagebackgroundmode) |
| `IMAGER` | UInt8 |  |  |
| `IMAGEG` | UInt8 |  |  |
| `IMAGEB` | UInt8 |  |  |
| `IMAGEALPHA` | UInt8 |  |  |
| `IMAGERGBA` | String |  |  |
| `BACKR` | UInt8 |  |  |
| `BACKG` | UInt8 |  |  |
| `BACKB` | UInt8 |  |  |
| `BACKALPHA` | UInt8 |  |  |
| `BACKRGBA` | String |  |  |
| `MEDIAFILENAME` | String |  |  |
| `CREATEDBY` | UInt8 |  | [CreateBy](MA3-Enums#createby) |
| `IPX` | Int16 |  |  |
| `IPY` | Int16 |  |  |
| `IPW` | Int16 |  |  |
| `IPH` | Int16 |  |  |
| `SOURCE` | UInt32 |  | [FixtureTypeSource](MA3-Enums#fixturetypesource) |
| `SHORTNAME` | String |  |  |
| `LONGNAME` | String |  |  |
| `DESCRIPTION` | String |  |  |
| `MANUFACTURER` | String |  |  |
| `USED` | UInt32 | yes |  |
| `REALUSED` | UInt32 | yes |  |
| `UNIVERSAL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CANHAVECHILDREN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CIRCLEINGEOMETRIES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SPECIALPURPOSE` | UInt32 |  | [SpecialPurposeFT](MA3-Enums#specialpurposeft) |
| `MVROBJECTTYPE` | UInt32 |  | [MvrObjectType](MA3-Enums#mvrobjecttype) |
| `SHAREGLOBAL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `VERSION` | Custom | yes |  |
| `IMAGEROTATION` | UInt8 |  |  |
| `IMAGEMIRROR` | UInt8 |  |  |
| `ORIGINALFILENAME` | String |  |  |
| `XYZ` | UInt8 | yes | [FixtureTypeXYZStatus](MA3-Enums#fixturetypexyzstatus) |

## FixtureTypeEditorColumnConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTCOLUMNS` | Custom |  |  |
| `ALLOWADDCONTENT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWADDNEWLINE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWMERGECHILDREN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `USERCHANGEDSORTING` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSINVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `INITIALWHITEFILTER` | UInt32 |  |  |
| `MOVECOLUMNS` | Method |  |  |

## FixtureTypeEditorSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |

## FixtureTypeFake

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FTREF` | Handle | yes |  |
| `USED` | UInt32 | yes |  |

## FixtureTypes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SOURCE` | Int32 |  | [SourceType](MA3-Enums#sourcetype) |

## FixtureTypesOverview

Container with no properties of its own beyond the common ones. Its children are: [FixtureTypeFake](MA3-Properties#fixturetypefake).

## Font

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |
| `TTFFILENAME` | String |  |  |
| `SIZE` | UInt16 |  |  |
| `SIZETYPE` | UInt8 |  | [FontSizeType](MA3-Enums#fontsizetype) |
| `DPI` | UInt16 |  |  |
| `FAMILY` | String |  |  |

## Fonts

Container with no properties of its own beyond the common ones. Its children are: [Font](MA3-Properties#font).

## FTFilters

Container with no properties of its own beyond the common ones.

## FTMacros

Container with no properties of its own beyond the common ones.

## FTPresets

Container with no properties of its own beyond the common ones.

## FTRDMPersonalityCollect

Container with no properties of its own beyond the common ones.

## FTSubfixture

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ATTRIBUTE1` | String | yes |  |
| `ATTRIBUTE2` | String | yes |  |
| `ATTRIBUTE3` | String | yes |  |
| `ATTRIBUTE4` | String | yes |  |
| `ATTRIBUTE5` | String | yes |  |
| `ATTRIBUTE6` | String | yes |  |
| `ATTRIBUTE7` | String | yes |  |
| `ATTRIBUTE8` | String | yes |  |
| `ATTRIBUTE9` | String | yes |  |
| `ATTRIBUTE10` | String | yes |  |
| `ATTRIBUTE11` | String | yes |  |
| `ATTRIBUTE12` | String | yes |  |
| `ATTRIBUTE13` | String | yes |  |
| `ATTRIBUTE14` | String | yes |  |
| `ATTRIBUTE15` | String | yes |  |
| `ATTRIBUTE16` | String | yes |  |
| `ATTRIBUTE17` | String | yes |  |
| `ATTRIBUTE18` | String | yes |  |
| `ATTRIBUTE19` | String | yes |  |
| `ATTRIBUTE20` | String | yes |  |
| `ATTRIBUTE21` | String | yes |  |
| `ATTRIBUTE22` | String | yes |  |
| `ATTRIBUTE23` | String | yes |  |
| `ATTRIBUTE24` | String | yes |  |
| `ATTRIBUTE25` | String | yes |  |
| `ATTRIBUTE26` | String | yes |  |
| `ATTRIBUTE27` | String | yes |  |
| `ATTRIBUTE28` | String | yes |  |
| `ATTRIBUTE29` | String | yes |  |
| `ATTRIBUTE30` | String | yes |  |
| `ATTRIBUTE31` | String | yes |  |
| `ATTRIBUTE32` | String | yes |  |
| `ATTRIBUTE33` | String | yes |  |
| `ATTRIBUTE34` | String | yes |  |
| `ATTRIBUTE35` | String | yes |  |
| `ATTRIBUTE36` | String | yes |  |
| `ATTRIBUTE37` | String | yes |  |
| `ATTRIBUTE38` | String | yes |  |
| `ATTRIBUTE39` | String | yes |  |
| `ATTRIBUTE40` | String | yes |  |
| `ATTRIBUTE41` | String | yes |  |
| `ATTRIBUTE42` | String | yes |  |
| `ATTRIBUTE43` | String | yes |  |
| `ATTRIBUTE44` | String | yes |  |
| `ATTRIBUTE45` | String | yes |  |
| `ATTRIBUTE46` | String | yes |  |
| `ATTRIBUTE47` | String | yes |  |
| `ATTRIBUTE48` | String | yes |  |
| `ATTRIBUTE49` | String | yes |  |
| `ATTRIBUTE50` | String | yes |  |
| `ATTRIBUTE51` | String | yes |  |
| `ATTRIBUTE52` | String | yes |  |
| `ATTRIBUTE53` | String | yes |  |
| `ATTRIBUTE54` | String | yes |  |
| `ATTRIBUTE55` | String | yes |  |
| `ATTRIBUTE56` | String | yes |  |
| `ATTRIBUTE57` | String | yes |  |
| `ATTRIBUTE58` | String | yes |  |
| `ATTRIBUTE59` | String | yes |  |
| `ATTRIBUTE60` | String | yes |  |
| `ATTRIBUTE61` | String | yes |  |
| `ATTRIBUTE62` | String | yes |  |
| `ATTRIBUTE63` | String | yes |  |
| `ATTRIBUTE64` | String | yes |  |
| `ATTRIBUTE65` | String | yes |  |
| `ATTRIBUTE66` | String | yes |  |
| `ATTRIBUTE67` | String | yes |  |
| `ATTRIBUTE68` | String | yes |  |
| `ATTRIBUTE69` | String | yes |  |
| `ATTRIBUTE70` | String | yes |  |
| `ATTRIBUTE71` | String | yes |  |
| `ATTRIBUTE72` | String | yes |  |
| `ATTRIBUTE73` | String | yes |  |
| `ATTRIBUTE74` | String | yes |  |
| `ATTRIBUTE75` | String | yes |  |
| `ATTRIBUTE76` | String | yes |  |
| `ATTRIBUTE77` | String | yes |  |
| `ATTRIBUTE78` | String | yes |  |
| `ATTRIBUTE79` | String | yes |  |
| `ATTRIBUTE80` | String | yes |  |
| `ATTRIBUTE81` | String | yes |  |
| `ATTRIBUTE82` | String | yes |  |
| `ATTRIBUTE83` | String | yes |  |
| `ATTRIBUTE84` | String | yes |  |
| `ATTRIBUTE85` | String | yes |  |
| `ATTRIBUTE86` | String | yes |  |
| `ATTRIBUTE87` | String | yes |  |
| `ATTRIBUTE88` | String | yes |  |
| `ATTRIBUTE89` | String | yes |  |
| `ATTRIBUTE90` | String | yes |  |
| `ATTRIBUTE91` | String | yes |  |
| `ATTRIBUTE92` | String | yes |  |
| `ATTRIBUTE93` | String | yes |  |
| `ATTRIBUTE94` | String | yes |  |
| `ATTRIBUTE95` | String | yes |  |
| `ATTRIBUTE96` | String | yes |  |
| `ATTRIBUTE97` | String | yes |  |
| `ATTRIBUTE98` | String | yes |  |
| `ATTRIBUTE99` | String | yes |  |
| `ATTRIBUTE100` | String | yes |  |
| `ATTRIBUTE101` | String | yes |  |
| `ATTRIBUTE102` | String | yes |  |
| `ATTRIBUTE103` | String | yes |  |
| `ATTRIBUTE104` | String | yes |  |
| `ATTRIBUTE105` | String | yes |  |
| `ATTRIBUTE106` | String | yes |  |
| `ATTRIBUTE107` | String | yes |  |
| `ATTRIBUTE108` | String | yes |  |
| `ATTRIBUTE109` | String | yes |  |
| `ATTRIBUTE110` | String | yes |  |
| `ATTRIBUTE111` | String | yes |  |
| `ATTRIBUTE112` | String | yes |  |
| `ATTRIBUTE113` | String | yes |  |
| `ATTRIBUTE114` | String | yes |  |
| `ATTRIBUTE115` | String | yes |  |
| `ATTRIBUTE116` | String | yes |  |
| `ATTRIBUTE117` | String | yes |  |
| `ATTRIBUTE118` | String | yes |  |
| `ATTRIBUTE119` | String | yes |  |
| `ATTRIBUTE120` | String | yes |  |
| `ATTRIBUTE121` | String | yes |  |
| `ATTRIBUTE122` | String | yes |  |
| `ATTRIBUTE123` | String | yes |  |
| `ATTRIBUTE124` | String | yes |  |
| `ATTRIBUTE125` | String | yes |  |
| `ATTRIBUTE126` | String | yes |  |
| `ATTRIBUTE127` | String | yes |  |
| `ATTRIBUTE128` | String | yes |  |

## GamutCollect

Container with no properties of its own beyond the common ones.

## Gel

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `KEY` | String |  |  |
| `COLOR` | Custom |  |  |
| `R` | Float |  |  |
| `G` | Float |  |  |
| `B` | Float |  |  |

## GelPool

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MANUFACTURER` | String |  |  |

## GelPools

Container with no properties of its own beyond the common ones. Its children are: [GelPool](MA3-Properties#gelpool).

## GelPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYPOOL` | String |  |  |
| `SHOWNAME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWKEY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## GelPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## GeneratorPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## GeneratorPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Generators

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## GeneratorTypes

Container with no properties of its own beyond the common ones. Its children are: [Bitmaps](MA3-Properties#bitmaps), [Generators](MA3-Properties#generators).

## Geometries

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `IGNOREENFORCEUNIQUECHILDNAMES` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Geometry

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `MODEL` | Handle |  |  |
| `POSX` | FloatLength |  |  |
| `POSY` | FloatLength |  |  |
| `POSZ` | FloatLength |  |  |
| `ROTX` | Float |  |  |
| `ROTY` | Float |  |  |
| `ROTZ` | Float |  |  |
| `ROTDIRECT` | Custom |  |  |
| `GRIDAUTO` | UInt32 |  | [EC_AutoGrid](MA3-Enums#ec-autogrid) |
| `GRIDSWAPXY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDINVZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GRIDX` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `GRIDY` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `GRIDZ` | Int32 |  | [EC_NoGrid](MA3-Enums#ec-nogrid) |
| `MERGEGEOMETRIES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## GestureManager

Container with no properties of its own beyond the common ones.

## GlobalSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOSAVEINTERVAL` | UInt8 |  | [AutoSaveMode](MA3-Enums#autosavemode) |
| `AUTOSAVECURRENTTIME` | UInt32 |  |  |
| `AUTOSAVESTARTTIME` | UInt32 |  |  |
| `AUTOSAVECOUNTDOWN` | String |  |  |
| `EXPORTCACHEDOBJECTSONSHOWSAVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ACCEPTED3RDPARTY` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENUMSHOWFILENAMEWHENDESCRIPTIONCHANGES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TIMECODEEVENTSRECORDINGFROM` | UInt64 |  | [TimecodeSingleUserRecord](MA3-Enums#timecodesingleuserrecord) |
| `PHASERRECIPESTEPLINKING` | UInt64 |  | [PhaserRecipeStepLinking](MA3-Enums#phaserrecipesteplinking) |
| `DSCPDMX` | UInt8 |  | [DSCPCodesDMX](MA3-Enums#dscpcodesdmx) |
| `DSCPMANETDATA` | UInt8 |  | [DSCPCodes](MA3-Enums#dscpcodes) |
| `DSCPNETWORKUPDATE` | UInt8 |  | [DSCPCodes](MA3-Enums#dscpcodes) |
| `DSCPDMXPROTOCOLS` | UInt8 |  | [DSCPCodes](MA3-Enums#dscpcodes) |
| `DSCPINOUTPROTOCOLS` | UInt8 |  | [DSCPCodes](MA3-Enums#dscpcodes) |
| `TTL` | UInt8 |  | [TTL](MA3-Enums#ttl) |
| `DSCPCONFIGURATION` | UInt8 |  |  |
| `DATAMERGEDEFAULTMODE` | UInt8 |  | [DataNegotiationModeDefault](MA3-Enums#datanegotiationmodedefault) |
| `DATAMERGEDEFAULTTIMEOUT` | Int64Time |  | [DataMergeTimeout](MA3-Enums#datamergetimeout) |

## GoboImage

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `WIDTH` | Int16 | yes |  |
| `HEIGHT` | Int16 | yes |  |
| `ADDALPHA` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## GoboImages

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## grandMA3Modules

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SAVEDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYREMOTE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FILTERRULES` | Custom | yes |  |
| `LASTCONNECTIONTIME` | UInt64 | yes |  |

## GrandMasterFader

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `KNOBTEXTURE` | Texture |  |  |
| `SLOTTEXTURE` | Texture |  |  |
| `UPPERTEXTURE` | Texture |  |  |
| `LOWERTEXTURE` | Texture |  |  |
| `ONOFFTEXTURE` | Texture |  |  |
| `BORDERTEXTURE` | Texture |  |  |
| `HEADLINETEXTURE` | Texture |  |  |
| `HEADLINECOLOR` | Handle |  |  |
| `KNOBCOLOR` | Handle |  |  |
| `KNOBCOLORFLASHEDUP` | Handle |  |  |
| `KNOBCOLORFLASHEDDOWN` | Handle |  |  |
| `SLOTCOLOR` | Handle |  |  |
| `UPPERCOLOR` | Handle |  |  |
| `LOWERCOLOR` | Handle |  |  |
| `ONCOLOR` | Handle |  |  |
| `OFFCOLOR` | Handle |  |  |
| `ALWAYSONCOLOR` | Handle |  |  |
| `DISABLEDCOLOR` | Handle |  |  |
| `BORDERCOLOR` | Handle |  |  |
| `INDICATORCOLOR` | Handle |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `HEADLINEDIMENSION` | Int16 |  |  |
| `BUTTONDIMENSION` | Int16 |  |  |
| `SLOTDIMENSION` | Int16 |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `SCROLLTYPE` | UInt8 |  | [ScrollType](MA3-Enums#scrolltype) |
| `MAXVALUE` | Int32 |  |  |
| `MINVALUE` | Int32 |  |  |
| `DRAWGRADIENT` | Bool |  |  |
| `USEDYNAMICINDICATORCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `RESETIFUNTARGETED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUE` | String | yes |  |
| `CHANGED` | Signal |  |  |
| `SET` | Action |  |  |

## GraphicsRoot

Container with no properties of its own beyond the common ones. Its children are: [ShaderProgramCollect](MA3-Properties#shaderprogramcollect), [TextureCollect](MA3-Properties#texturecollect), [MonitorCollect](MA3-Properties#monitorcollect), [PultCollect](MA3-Properties#pultcollect).

## GridBase

Container with no properties of its own beyond the common ones. Its children are: [FixtureSheetGridData](MA3-Properties#fixturesheetgriddata), [GridSelection](MA3-Properties#gridselection), [GridSettings](MA3-Properties#gridsettings).

## GridColumn

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `VISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## GridColumnConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTCOLUMNS` | Custom |  |  |
| `ALLOWADDCONTENT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWADDNEWLINE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWMERGECHILDREN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `USERCHANGEDSORTING` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSINVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `INITIALWHITEFILTER` | UInt32 |  |  |
| `MOVECOLUMNS` | Method |  |  |

## GridColumnConfigurationCollect

Container with no properties of its own beyond the common ones. Its children are: [RecipeGridColumnConfiguration](MA3-Properties#recipegridcolumnconfiguration), [GridColumnConfiguration](MA3-Properties#gridcolumnconfiguration), [FixtureChannelGridColumnConfiguration](MA3-Properties#fixturechannelgridcolumnconfiguration), [TrackSheetGridColumnConfiguration](MA3-Properties#tracksheetgridcolumnconfiguration), [TimecodeGridColumnConfiguration](MA3-Properties#timecodegridcolumnconfiguration), [DBObjectGridColumnConfiguration](MA3-Properties#dbobjectgridcolumnconfiguration), [FixtureTypeEditorColumnConfiguration](MA3-Properties#fixturetypeeditorcolumnconfiguration).

## GridColumnFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INCLUSIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## GridColumnFilterCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SELECTEDFILTER` | String |  | [GridColumnFilterCollect](MA3-Enums#gridcolumnfiltercollect) |

## GridColumnNamesAndBitsFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INCLUSIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BITS` | Custom |  |  |

## GridColumnNamesFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INCLUSIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## GridColumnRegistry

Container with no properties of its own beyond the common ones. Its children are: [GridColumnConfiguration](MA3-Properties#gridcolumnconfiguration), [DBObjectGridColumnConfiguration](MA3-Properties#dbobjectgridcolumnconfiguration).

## GridContentFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MODE` | UInt8 |  | [GridContentFilterMode](MA3-Enums#gridcontentfiltermode) |

## GridLine

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `VISIBLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SIZE` | Int16 |  |  |

## GridObjectContentFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MODE` | UInt8 |  | [GridContentFilterMode](MA3-Enums#gridcontentfiltermode) |

## GridObjectContentFilterItem

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `COLUMNS` | Custom |  |  |
| `FILTER` | String |  |  |
| `ENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EQUAL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `COLUMN` | String |  |  |
| `POPUPFILTER` | String |  |  |

## GridPatchContentFilterItem

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `COLUMNS` | Custom |  |  |
| `FILTER` | String |  |  |
| `ENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EQUAL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `COLUMN` | String |  |  |
| `POPUPFILTER` | String |  |  |

## GridSelection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SELECTEDITEMS` | Custom | yes |  |

## GridSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |

## Group

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MODE` | UInt8 |  | [GroupMasterMode](MA3-Enums#groupmastermode) |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |

## GroupPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## GroupPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Groups

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Hardkey

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CODE` | Int32 |  | [VirtualKeyCode](MA3-Enums#virtualkeycode) |
| `EXECUTORINDEX` | UInt32 |  | [None](MA3-Enums#none) |
| `SPECIALEXECUTOR` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |
| `DISABLE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## HardkeyButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `TEXTLEFTCORNER` | String |  |  |
| `DRAWSHORTCUTINFO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LEDTOKEN` | String |  |  |
| `ONOFFTEXTURE` | Texture |  |  |
| `ONCOLOR` | Handle |  |  |
| `OFFCOLOR` | Handle |  |  |
| `TOGGLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWCSHELP` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CLEARONTOGGLERELEASE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## Hardkeys

Container with no properties of its own beyond the common ones. Its children are: [Hardkey](MA3-Properties#hardkey).

## HardwareConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MODULEVERSION` | String |  |  |
| `ISWING` | Bool |  | [YesNo](MA3-Enums#yesno) |

## HardwareConfigurations

Container with no properties of its own beyond the common ones. Its children are: [HardwareConfiguration](MA3-Properties#hardwareconfiguration).

## HardwareIoConnectors

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DMXPORTCOUNT` | UInt32 |  |  |
| `DMXPORTDEFAULTDIRECTION` | UInt32 |  |  |
| `TIMECODEPORTSIN` | UInt16 |  |  |
| `TIMECODEPORTSOUT` | UInt16 |  |  |
| `DCIOPORTS` | UInt32 |  |  |
| `DIGITALIOPORTS` | UInt32 |  |  |
| `MIDICOUNT` | UInt32 |  |  |

## HardwareStatus

Container with no properties of its own beyond the common ones. Its children are: [ExecutorKeyStatus](MA3-Properties#executorkeystatus), [BatteryStatus](MA3-Properties#batterystatus).

## HelperWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## HelpViewerWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `ZOOMFACTOR` | Int32 |  | [ZoomFactor](MA3-Enums#zoomfactor) |

## HID

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SAVEDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYREMOTE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FILTERRULES` | Custom | yes |  |

## HostTypes

Container with no properties of its own beyond the common ones. Its children are: [NetworkStations](MA3-Properties#networkstations).

## IDs

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MAXID` | UInt32 | yes |  |
| `USED` | UInt32 | yes |  |

## IDTypes

Container with no properties of its own beyond the common ones. Its children are: [IDs](MA3-Properties#ids).

## Image

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `WIDTH` | Int16 | yes |  |
| `HEIGHT` | Int16 | yes |  |
| `ADDALPHA` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## Images

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## IndicatorButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `TEXTLEFTCORNER` | String |  |  |

## IndicatorControl

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |

## Interface

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DHCP` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `GATEWAY` | String |  |  |
| `MAC` | String | yes |  |
| `LINK` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLOWEDFORDMX` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SPEEDMBS` | Bool |  | [100_1000](MA3-Enums#100-1000) |
| `DHCPTIMEOUT` | String |  |  |
| `DNS` | String |  |  |

## Interfaces

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `UPDATEINTERFACES` | Method |  |  |
| `SETINTERFACES` | Method |  |  |
| `WEBADDRESSES` | Custom | yes |  |
| `WEBADDRESSNAMES` | Custom | yes |  |
| `WEBADDRESSESLINKED` | Custom | yes |  |

## Item

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SIZEPOLICY` | UInt8 |  | [LayoutSizePolicy](MA3-Enums#layoutsizepolicy) |
| `SIZE` | Custom |  |  |
| `MINSIZE` | Size |  |  |
| `REALSIZE` | Int16 | yes |  |

## ItemCollectColumns

Container with no properties of its own beyond the common ones. Its children are: [Item](MA3-Properties#item).

## ItemCollectRows

Container with no properties of its own beyond the common ones. Its children are: [Item](MA3-Properties#item).

## Key

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SEED` | String |  |  |
| `BSLOCK` | Custom |  |  |
| `BSKEY` | Custom |  |  |
| `MANET` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMOTECALL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TERMINAL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## Keyboard

Container with no properties of its own beyond the common ones.

## KeyboardKey

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYCODE` | Int16 |  | [KeyboardCodes](MA3-Enums#keyboardcodes) |
| `VALUE` | String |  |  |
| `VALUESHIFTED` | String |  |  |
| `VALUERIGHTALTED` | String |  |  |
| `KEYISMODIFIER` | Bool |  | [YesNo](MA3-Enums#yesno) |

## KeyboardLayout

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SHORTNAME` | String |  |  |

## KeyboardLayouts

Container with no properties of its own beyond the common ones. Its children are: [KeyboardLayout](MA3-Properties#keyboardlayout).

## KeyboardShortcut

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYCODE` | Int32 |  | [SCVirtualKeyCode](MA3-Enums#scvirtualkeycode) |
| `EXECUTORINDEX` | UInt32 |  | [GrandKnob](MA3-Enums#grandknob) |
| `SPECIALEXEC` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |
| `SHORTCUT` | Custom |  |  |

## KeyboardShortCuts

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYBOARDSHORTCUTSACTIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ONRESETTODEFAULT` | Action |  |  |

## KeyboardShortcutsToggleIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |

## KeyModifier

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MODIFIER` | String |  |  |
| `VALUE` | String |  |  |
| `VALUESHIFTED` | String |  |  |

## KeyRegistry

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEY` | Handle |  |  |

## Layers

Container with no properties of its own beyond the common ones. Its children are: [FixtureLayer](MA3-Properties#fixturelayer).

## Layout

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `POSITIONX` | Int16 |  |  |
| `POSITIONY` | Int16 |  |  |
| `DIMENSIONW` | Int16 |  |  |
| `DIMENSIONH` | Int16 |  |  |
| `USEDX` | Int16 | yes |  |
| `USEDY` | Int16 | yes |  |
| `USEDW` | Int16 | yes |  |
| `USEDH` | Int16 | yes |  |
| `CANVASAPPEARANCE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `VIEWPOSACTIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `VIEWPOSSCALE` | Double |  |  |
| `VIEWPOSX` | Int32 |  |  |
| `VIEWPOSY` | Int32 |  |  |
| `MARKERS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `VALUECOLORS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RENDERSTYLE` | UInt8 |  | [Render Style](MA3-Enums#render-style) |
| `FIRSTSELECTEDINDEX` | UInt32 | yes |  |
| `AXISSYSTEM` | Int8 |  | [AxisSystem](MA3-Enums#axissystem) |
| `ROTATIONMODE` | Int8 |  | [RotationMode](MA3-Enums#rotationmode) |
| `LAYOUTTYPE` | Int8 |  | [LayoutType](MA3-Enums#layouttype) |
| `AXISGROUPTYPE` | Int8 |  | [AxisGroupType](MA3-Enums#axisgrouptype) |
| `ENCODERFUNCTION` | Int8 |  | [EncoderFunctionLayoutView](MA3-Enums#encoderfunctionlayoutview) |
| `GRIDDIRECTION` | Int8 |  | [Enums](MA3-Enums#enums) |
| `GRIDROWORDER` | Int8 |  | [RowOrder](MA3-Enums#roworder) |
| `GRIDCOLUMNORDER` | Int8 |  | [ColumnOrder](MA3-Enums#columnorder) |
| `COLUMNS` | Double |  |  |
| `ROWS` | Double |  |  |
| `COLUMNSINTERVAL` | Double |  |  |
| `ROWSINTERVAL` | Double |  |  |
| `STARTX` | Double |  |  |
| `LENGTHX` | Double |  |  |
| `STARTY` | Double |  |  |
| `LENGTHY` | Double |  |  |
| `STARTZ` | Double |  |  |
| `LENGTHZ` | Double |  |  |
| `RADIUSSTART` | Double |  |  |
| `RADIUSDELTA` | Double |  |  |
| `ANGLESTART` | Double |  |  |
| `ANGLERANGE` | Double |  |  |
| `CAMERAINDEX` | Double |  | [Enums](MA3-Enums#enums) |
| `SCALE` | Double |  |  |
| `RATIO` | Double |  |  |
| `MOVEX` | Double |  |  |
| `MOVEY` | Double |  |  |
| `ARRANGEONCHANGE` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `SENDCHANGESWHILEENCODEREVENT` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `EDITFROMENCODERBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |

## LayoutCameraObject

Container with no properties of its own beyond the common ones.

## LayoutElementDefaults

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ELEMENTTYPE` | UInt8 |  | [AssignType](MA3-Enums#assigntype) |
| `ACTION` | Token |  | [AssignmentButtonFunctionsView](MA3-Enums#assignmentbuttonfunctionsview) |
| `WIDTH` | Int16 |  |  |
| `HEIGHT` | Int16 |  |  |
| `BAR` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `OBJECTNAME` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `ID` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `ICON` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `VALUE` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `INDICATORBAR` | UInt32 |  | [LayoutVisibility](MA3-Enums#layoutvisibility) |
| `SELECTIONRELEVANCE` | UInt8 |  | [LayoutElementSelectionRelevance](MA3-Enums#layoutelementselectionrelevance) |
| `BORDER` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `BORDERSIZE` | Int16 |  |  |
| `BORDERCOLOR` | RGBA8 |  |  |
| `OBJECTTEXTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `CUSTOMTEXTCOLOR` | RGBA8 |  |  |
| `CUSTOMTEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `CUSTOMTEXTALIGNMENTV` | UInt8 |  | [LayoutElementAlignmentV](MA3-Enums#layoutelementalignmentv) |
| `CUSTOMTEXTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `FULLRESOLUTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RENDERSTYLE` | UInt8 |  | [Render Style](MA3-Enums#render-style) |

## LayoutElementDefaultsCollect

Container with no properties of its own beyond the common ones. Its children are: [LayoutElementDefaults](MA3-Properties#layoutelementdefaults).

## LayoutPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## LayoutPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Layouts

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## LayoutViewSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `LAYOUT` | Handle |  |  |
| `TOOL` | UInt8 |  | [LayoutTool](MA3-Enums#layouttool) |
| `CANVASFITMODE` | UInt8 |  | [LayoutStretch](MA3-Enums#layoutstretch) |
| `VISIBLEGRID` | Int16 |  |  |
| `SNAPGRID` | Int16 |  |  |
| `GRIDCOLOR` | RGBA8 |  |  |
| `PADDINGLEFT` | Int16 |  |  |
| `PADDINGRIGHT` | Int16 |  |  |
| `PADDINGTOP` | Int16 |  |  |
| `PADDINGBOTTOM` | Int16 |  |  |
| `GRIDSTYLE` | UInt8 |  | [LayoutGridStyle](MA3-Enums#layoutgridstyle) |
| `SNAPTOGRID` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SETUP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSELECTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONMODE` | UInt32 |  | [SelectionModeLayout](MA3-Enums#selectionmodelayout) |
| `FITTYPE` | UInt8 |  | [LayoutFitType](MA3-Enums#layoutfittype) |
| `SCALE` | Double |  |  |
| `ASPECT` | Double |  |  |
| `SCROLLH` | Custom |  |  |
| `SCROLLV` | Custom |  |  |
| `LAYOUTOUTPUTSELECTION` | UInt16 |  | [LayoutOutputSelection](MA3-Enums#layoutoutputselection) |
| `FILTER` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `LASSOFILTER` | UInt8 |  | [LayoutLassoSelectionFilter](MA3-Enums#layoutlassoselectionfilter) |

## LayoutViewSettingsCollect

Container with no properties of its own beyond the common ones.

## LedDefinition

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CODE` | Int32 |  | [VirtualKeyCode](MA3-Enums#virtualkeycode) |
| `R` | Int16 |  | [None](MA3-Enums#none) |
| `G` | Int16 |  | [None](MA3-Enums#none) |
| `B` | Int16 |  | [None](MA3-Enums#none) |
| `EXECUTORINDEX` | UInt32 |  | [None](MA3-Enums#none) |
| `SPECIALEXECUTOR` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |
| `DEFAULTEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ISBUTTON` | UInt8 |  |  |
| `DESKLIGHTS` | UInt8 |  | [DeskLightChannel](MA3-Enums#desklightchannel) |
| `ANIMATIONPOS` | UInt32 |  |  |
| `DISABLE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## LedDefinitions

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `HASBOOTANIMATION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BOOTANIMATIONLENGTH` | Int32 |  |  |

## Library

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILTERS` | Custom | yes |  |
| `LIBRARYDESTINATION` | Handle |  |  |
| `LIBRARYPATH` | String | yes |  |
| `OPTIONALLIBRARYPATH` | String | yes |  |
| `USECACHE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DUMPCONTENT` | Method |  |  |

## LivePatch3dSelection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `AXISSYSTEM` | Int8 |  | [AxisSystem](MA3-Enums#axissystem) |
| `ROTATIONMODE` | Int8 |  | [RotationMode](MA3-Enums#rotationmode) |
| `LAYOUTTYPE` | Int8 |  | [LayoutType](MA3-Enums#layouttype) |
| `AXISGROUPTYPE` | Int8 |  | [AxisGroupType](MA3-Enums#axisgrouptype) |
| `ENCODERFUNCTION` | Int8 |  | [EncoderFunction](MA3-Enums#encoderfunction) |
| `ENCODERRESOLUTION3D` | Int8 |  | [EncoderResolution3d](MA3-Enums#encoderresolution3d) |
| `GRIDDIRECTION` | Int8 |  | [Enums](MA3-Enums#enums) |
| `GRIDROWORDER` | Int8 |  | [RowOrder](MA3-Enums#roworder) |
| `GRIDCOLUMNORDER` | Int8 |  | [ColumnOrder](MA3-Enums#columnorder) |
| `COLUMNS` | Double |  |  |
| `ROWS` | Double |  |  |
| `COLUMNSINTERVAL` | Double |  |  |
| `ROWSINTERVAL` | Double |  |  |
| `STARTX` | Double |  |  |
| `LENGTHX` | Double |  |  |
| `STARTY` | Double |  |  |
| `LENGTHY` | Double |  |  |
| `STARTZ` | Double |  |  |
| `LENGTHZ` | Double |  |  |
| `RADIUSSTART` | Double |  |  |
| `RADIUSDELTA` | Double |  |  |
| `ANGLESTART` | Double |  |  |
| `ANGLERANGE` | Double |  |  |
| `ARRANGEONCHANGE` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `SENDCHANGESWHILEENCODEREVENT` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `COUNTTOTALSELECTED` | UInt32 | yes |  |
| `COUNTFULLYSELECTED` | UInt32 | yes |  |
| `SELECTEDATTRIBUTES` | Custom | yes |  |
| `SETUPMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LASTSELECTEDGROUP` | Handle | yes |  |

## LoadedPlaybacks

Container with no properties of its own beyond the common ones.

## LocalSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTLANGUAGE` | String |  |  |
| `REMEMBEREDUSER` | String |  |  |
| `SELECTEDDRIVE` | String |  |  |
| `SELECTEDDRIVEOBJECT` | Handle | yes |  |
| `EULAACCEPTED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FORCELOGIN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWRELEASENOTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SYSTEMGUID` | Custom |  |  |
| `FORCESETONPCSYSTEMTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ONPCSYSTEMTIMEOFFSET` | UInt64 |  |  |
| `RESOLUTIONLIMIT` | UInt8 |  | [ResolutionLimitUnlimited](MA3-Enums#resolutionlimitunlimited) |
| `CONNECTIONLIMIT` | UInt8 |  | [ConnectionLimitOnPC](MA3-Enums#connectionlimitonpc) |
| `ONPCMIDIOUTDEVICENAME` | String |  |  |
| `ONPCMIDIINDEVICENAME` | String |  |  |
| `ONPCAUDIOINDEVICENAME` | String |  | AudioInDeviceList |
| `AUDIOOUTDEVICENAME` | String |  | AudioOutDeviceList |
| `ONPCMIDIFROMWING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ONPCMIDITIMECODESLOT` | UInt32 |  | [SignalSlot](MA3-Enums#signalslot) |
| `ONPCMIDIOFFSET` | Int32 |  |  |
| `ONPCUSEVIZKEY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STARTUPSHOWFILENAME` | String |  |  |
| `STARTUPBROWSERFILTER` | UInt8 |  | [StartupBrowserFilter](MA3-Enums#startupbrowserfilter) |
| `STARTUPSHOWFILEFILTER` | UInt8 |  |  |
| `MOUSECURSORSIZE` | UInt32 |  | [MouseCursorSize](MA3-Enums#mousecursorsize) |
| `MOUSESPEED` | UInt32 |  | [MouseSpeed](MA3-Enums#mousespeed) |
| `CLEARSOUNDDEVICEENUMS` | Method |  |  |

## LogicalChannel

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `ATTRIBUTE` | Handle |  |  |
| `SNAP` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `MASTER` | UInt32 |  | [MasterReaction](MA3-Enums#masterreaction) |
| `MIBFADE` | Int64Time |  | [TimeDefault](MA3-Enums#timedefault) |
| `MIB` | UInt32 |  | [Disabled](MA3-Enums#disabled) |
| `DMXCHANGETIMELIMIT` | Int64Time |  | [TimeDefault](MA3-Enums#timedefault) |
| `DMXCURVE` | Handle |  |  |

## LogInterface

Container with no properties of its own beyond the common ones. Its children are: [TimeLogBuffer](MA3-Properties#timelogbuffer).

## LogoButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `LOGOICON` | Texture |  |  |
| `LOGOICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `LOGOICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |

## Macro

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `CLI` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TYPE` | String | yes |  |
| `LINENO` | String | yes |  |
| `LINENAME` | String | yes |  |
| `LINECOMMAND` | String | yes |  |
| `USER` | String | yes |  |
| `TRIGGER` | String | yes |  |

## MacroLine

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `COMMAND` | String |  |  |
| `WAIT` | Int64Time |  | [MacroLineWait](MA3-Enums#macrolinewait) |
| `ENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADDTOCMDLINE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `EXECUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## MacroPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [MacroPoolAction](MA3-Enums#macropoolaction) |

## MacroPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Macros

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## MAnetSocket

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `HOSTNAME` | String |  |  |
| `SESSION` | String |  |  |
| `LOCATION` | String |  |  |
| `SHOWFILE` | String |  |  |
| `PRIMARYIP` | Custom | yes |  |
| `MULTICASTBASE` | Custom |  | [MultiCastBase](MA3-Enums#multicastbase) |
| `INTERFACE` | String |  |  |
| `MASTERPRIORITY` | UInt8 |  | [MasterPriority](MA3-Enums#masterpriority) |
| `PUPRIORITY` | UInt8 | yes | [PUPriority](MA3-Enums#pupriority) |
| `STATUS` | UInt8 | yes | [HostStatus](MA3-Enums#hoststatus) |
| `FUNCTIONAL` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SESSIONMANAGER` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `REMOTEIP` | Custom |  |  |
| `ENABLENETWORK` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEREMOTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEINVITE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLESFTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKDATAMERGE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISABLETIMEOUTS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEREMOTEHID` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `VERSION` | Custom | yes |  |
| `BRANCH` | String | yes |  |
| `PACKETLOSSSIMULATION` | UInt32 |  |  |
| `PACKETLOSSRANDOMIZED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HOSTSTATUSSTABLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HOSTTYPE` | UInt8 | yes | [HostType](MA3-Enums#hosttype) |
| `HOSTSUBTYPE` | UInt8 | yes | [HostSubType](MA3-Enums#hostsubtype) |
| `SESSIONFILTER` | UInt8 |  | [NetworkFilter](MA3-Enums#networkfilter) |
| `SOFTWAREFILTER` | UInt8 |  | [NetworkFilter](MA3-Enums#networkfilter) |
| `EXTRASTATUSINFO` | UInt8 | yes | [ExtraStatusInfo](MA3-Enums#extrastatusinfo) |
| `SELECTEDUPDATEFILE` | String |  |  |
| `EXTRAINITPACKETS` | UInt8 |  |  |

## MasterGrand

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `NORMEDVALUE` | Int32 |  |  |
| `FADERENABLE` | UInt32 |  | [FaderEnable](MA3-Enums#faderenable) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `LEARNMODE` | UInt8 |  | [LearnMode](MA3-Enums#learnmode) |

## MasterPlayback

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `NORMEDVALUE` | Int32 |  |  |
| `FADERENABLE` | UInt32 |  | [FaderEnable](MA3-Enums#faderenable) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `LEARNMODE` | UInt8 |  | [LearnMode](MA3-Enums#learnmode) |

## MasterPoolGrand

Container with no properties of its own beyond the common ones. Its children are: [MasterGrand](MA3-Properties#mastergrand).

## MasterPoolPlayback

Container with no properties of its own beyond the common ones. Its children are: [MasterPlayback](MA3-Properties#masterplayback).

## MasterPoolSelected

Container with no properties of its own beyond the common ones. Its children are: [MasterSelected](MA3-Properties#masterselected).

## MasterPoolSpeed

Container with no properties of its own beyond the common ones. Its children are: [MasterSpeed](MA3-Properties#masterspeed).

## MasterPoolTiming

Container with no properties of its own beyond the common ones. Its children are: [MasterTiming](MA3-Properties#mastertiming).

## Masters

Container with no properties of its own beyond the common ones. Its children are: [MasterPoolSelected](MA3-Properties#masterpoolselected), [MasterPoolGrand](MA3-Properties#masterpoolgrand), [MasterPoolSpeed](MA3-Properties#masterpoolspeed), [MasterPoolPlayback](MA3-Properties#masterpoolplayback), [MasterPoolTiming](MA3-Properties#masterpooltiming).

## MasterSelected

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `NORMEDVALUE` | Int32 |  |  |
| `FADERENABLE` | UInt32 |  | [FaderEnable](MA3-Enums#faderenable) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `LEARNMODE` | UInt8 |  | [LearnMode](MA3-Enums#learnmode) |

## MasterSpeed

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `NORMEDVALUE` | Int32 |  |  |
| `FADERENABLE` | UInt32 |  | [FaderEnable](MA3-Enums#faderenable) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `LEARNMODE` | UInt8 |  | [LearnMode](MA3-Enums#learnmode) |
| `LEARNRESPECTSSPEEDSCALE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOINCREASESPEEDSCALE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## MasterTiming

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `NORMEDVALUE` | Int32 |  |  |
| `FADERENABLE` | UInt32 |  | [FaderEnable](MA3-Enums#faderenable) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `LEARNMODE` | UInt8 |  | [LearnMode](MA3-Enums#learnmode) |

## MasterWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `NONDEFAULTONLY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWBUTTONBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MASTERTITLEFUNCTION` | UInt32 |  | [MasterTitleFunction](MA3-Enums#mastertitlefunction) |
| `BUTTONMODE` | UInt32 |  | [ButtonModeFunction](MA3-Enums#buttonmodefunction) |
| `BUTTONMODESPEEDMASTER` | UInt32 |  | [ButtonModeFunctionSpeedMaster](MA3-Enums#buttonmodefunctionspeedmaster) |
| `SELECTEDTAB` | UInt8 |  |  |
| `SELECTEDDATAPOOL` | String |  |  |

## MasterWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## Material

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTURENAME` | String | yes |  |
| `CULLMODE` | Int8 |  | [CullMode](MA3-Enums#cullmode) |
| `COLOR` | Custom |  |  |
| `SELFEMITTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CONT.SIZE` | UInt64 | yes |  |
| `DEVELOPER` | String | yes |  |
| `CONT.REF` | UInt64 | yes |  |
| `INVISIBLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTURESIZE` | String | yes |  |

## Materials

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## MAtrick

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |

## MAtricks

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## MatricksIndicatorButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `OVERRIDESINDICATOR` | Texture |  |  |
| `OVERRIDESINDICATORBACKCOLOR` | Handle |  |  |

## MatricksPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## MatricksPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## MatricksWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `ENABLEX` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEY` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEZ` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEGRID` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLESHUFFLE` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLELAYERS` | UInt16 |  | [YesNo](MA3-Enums#yesno) |

## MediaPools

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MEMORYLIMIT` | Int64 | yes |  |

## Menu

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `AUTHOR` | String |  |  |
| `VERSION` | Custom |  |  |
| `PATH` | String |  |  |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `DESTROYONLYONUSERINTERACTION` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYFROM` | UInt32 |  | [DisplayNumber](MA3-Enums#displaynumber) |
| `DISPLAYTO` | UInt32 |  | [DisplayNumber](MA3-Enums#displaynumber) |
| `PLACEMENT` | UInt8 |  | [PluginPlacement](MA3-Enums#pluginplacement) |
| `PULTTYPE` | UInt8 |  | [PultType](MA3-Enums#pulttype) |
| `HOSTTYPE` | UInt8 |  | [HostType](MA3-Enums#hosttype) |
| `HOSTSUBTYPE` | UInt8 |  | [HostSubType](MA3-Enums#hostsubtype) |
| `HOSTOS` | UInt8 |  | [HostOs](MA3-Enums#hostos) |
| `DISPLAYINDEXCONFIGURABLE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYEXCLUDEMASK` | UInt32 |  |  |
| `CORE` | UInt16 |  | [YesNo](MA3-Enums#yesno) |

## Menus

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## Mesh

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `VERTICESCOUNT` | UInt32 | yes |  |
| `TRIANGLECOUNT` | UInt32 | yes |  |
| `ORGVERTICESCOUNT` | UInt32 | yes |  |
| `ORGMESHCOUNT` | UInt64 | yes |  |
| `CONTENTSIZE` | UInt32 | yes |  |
| `BOUNDINGBOX` | String | yes |  |
| `MESHCOUNT` | UInt32 | yes |  |
| `RATIO` | Custom | yes |  |
| `DIMENSION` | Custom | yes |  |
| `IMPORTPATH` | String |  |  |

## Meshes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## MeshImage

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `WIDTH` | Int16 | yes |  |
| `HEIGHT` | Int16 | yes |  |
| `ADDALPHA` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## MeshImagePool

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## MessageCategory

Container with no properties of its own beyond the common ones. Its children are: [MessagePriority](MA3-Properties#messagepriority).

## MessageCenter

Container with no properties of its own beyond the common ones.

## MessageCenterInfoButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |

## MessageCenterSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `MESSAGEGRIDSETTINGS` | Custom | yes |  |
| `STATUSCENTERSETTINGS` | Custom | yes |  |
| `REMEMBEREDTAB` | UInt8 |  | [MessageCenterRememberedTab](MA3-Enums#messagecenterrememberedtab) |
| `SHOWTABS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## MessageGridSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `VIEW` | UInt8 |  | [GE_MGSWindowMode](MA3-Enums#ge-mgswindowmode) |
| `CATEGORY` | UInt8 |  | [MessageCategoryName](MA3-Enums#messagecategoryname) |
| `PRIORITY` | UInt8 |  | [MessagePriority](MA3-Enums#messagepriority) |
| `SHOWDESCRIPTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DESCRIPTIONSPLITSIZE` | Int16 |  |  |

## MessageGridSettingsCollect

Container with no properties of its own beyond the common ones.

## MessageNotificationSettings

Container with no properties of its own beyond the common ones. Its children are: [MessageCategory](MA3-Properties#messagecategory).

## MessagePriority

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `NOTIFICATIONTYPE` | UInt8 |  | [GE_MessageNotificationType](MA3-Enums#ge-messagenotificationtype) |
| `NOTIFICATIONVISIBILITYMASK` | UInt8 |  |  |

## MetaFile

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |
| `FILESIZE` | UInt64 | yes |  |
| `FILETIME` | UInt64 | yes |  |
| `PATH` | String |  |  |
| `DESCRIPTION` | String | yes |  |

## MIDIDeviceDescription

Container with no properties of its own beyond the common ones.

## MidiInDescriptions

Container with no properties of its own beyond the common ones. Its children are: [MIDIDeviceDescription](MA3-Properties#mididevicedescription).

## MidiMonitor

Container with no properties of its own beyond the common ones.

## MidiOutDescriptions

Container with no properties of its own beyond the common ones. Its children are: [MIDIDeviceDescription](MA3-Properties#mididevicedescription).

## MIDIRemotes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ENABLED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FEEDBACKINPUT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## MidiSettings

Container with no properties of its own beyond the common ones.

## MidiShowControl

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INPUTDEVICE` | UInt8 |  |  |
| `OUTPUTDEVICE` | UInt8 |  |  |
| `INPUTGROUP` | UInt8 |  |  |
| `OUTPUTGROUP` | UInt8 |  |  |
| `OUTPUTEXECUTOR` | UInt16 |  | [MidiShowControlExecMode](MA3-Enums#midishowcontrolexecmode) |
| `INPUTCOMMAND` | UInt8 |  | [MidiShowControlCommandMode](MA3-Enums#midishowcontrolcommandmode) |
| `OUTPUTCOMMAND` | UInt8 |  | [MidiShowControlCommandMode](MA3-Enums#midishowcontrolcommandmode) |
| `SENDTO` | UInt16 |  | [MidiShowControlSendTo](MA3-Enums#midishowcontrolsendto) |
| `KEYROW100START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `KEYROW200START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `KEYROW300START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `KEYROW400START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `FADERROW100START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `FADERROW200START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `FADERROW300START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `FADERROW400START` | UInt16 |  | [MidiShowControlRowDisabled](MA3-Enums#midishowcontrolrowdisabled) |
| `ENABLEINPUT` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEOUTPUT` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYINPUTINSYSTEMMONITOR` | UInt16 |  | [Yes](MA3-Enums#yes) |
| `DISPLAYOUTPUTINSYSTEMMONITOR` | UInt16 |  | [Yes](MA3-Enums#yes) |
| `INPUTDATAPOOL` | UInt32 |  | [LinkRemoteDatapool](MA3-Enums#linkremotedatapool) |
| `OUTPUTDATAPOOL` | UInt32 |  | [LinkRemoteDatapool](MA3-Enums#linkremotedatapool) |

## Model

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `LENGTH` | FloatLength |  |  |
| `WIDTH` | FloatLength |  |  |
| `HEIGHT` | FloatLength |  |  |
| `DIMENSIONSFOLLOWRATIO` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `CASTSHADOW` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `MESH` | Handle |  |  |
| `FILE` | String |  |  |
| `SVGOFFSETX` | Float |  |  |
| `SVGOFFSETY` | Float |  |  |
| `SVGSIDEOFFSETX` | Float |  |  |
| `SVGSIDEOFFSETY` | Float |  |  |
| `SVGFRONTOFFSETX` | Float |  |  |
| `SVGFRONTOFFSETY` | Float |  |  |
| `MVRSCALEX` | Float |  |  |
| `MVRSCALEY` | Float |  |  |
| `MVRSCALEZ` | Float |  |  |

## Models

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `IGNOREENFORCEUNIQUECHILDNAMES` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Monitor

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Int16 | yes |  |
| `Y` | Int16 | yes |  |
| `WIDTH` | Int16 | yes |  |
| `HEIGHT` | Int16 | yes |  |
| `HZ` | Int32 | yes |  |
| `DPI` | Int32 | yes |  |
| `PHYSSIZEMM` | 2Ints | yes |  |

## MonitorCollect

Container with no properties of its own beyond the common ones. Its children are: [Monitor](MA3-Properties#monitor).

## Mouse

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ABSPOS` | 2Ints | yes |  |
| `DISPLAYINDEX` | UInt32 | yes |  |
| `CURSOR` | String |  |  |
| `VISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDEINTERVAL` | UInt64 |  |  |

## MouseCollect

Container with no properties of its own beyond the common ones. Its children are: [Mouse](MA3-Properties#mouse).

## MouseDevices

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SAVEDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYREMOTE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FILTERRULES` | Custom | yes |  |

## MultiPatchBase

Container with no properties of its own beyond the common ones.

## MVRFileCollect

Container with no properties of its own beyond the common ones.

## MVRServiceCollect

Container with no properties of its own beyond the common ones.

## MVRxchange

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `GROUPNAME` | String |  |  |
| `INTERFACE` | String |  |  |

## NDI

Container with no properties of its own beyond the common ones.

## NEParamsStatusIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `ACTIVEICON` | Texture |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `INACTIVEICONCOLOR` | Handle |  |  |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOCALONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## NetworkIP

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `IP` | String |  |  |
| `MASK` | String |  |  |

## NetworkStation

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `IP` | String |  |  |
| `SESSION` | String | yes |  |
| `LOCATION` | String | yes |  |
| `SHOWFILE` | String | yes |  |
| `STATUS` | String | yes |  |
| `MASTERPRIO` | String | yes |  |
| `VERSIONBIG` | String | yes |  |
| `VERSIONSMALL` | String | yes |  |
| `ENABLED` | String | yes |  |
| `ONLINETIME` | String | yes |  |
| `SESSIONINDEX` | String | yes |  |
| `SESSIONSLOT` | String | yes |  |
| `REMOTEIP` | String | yes |  |
| `MASK` | String | yes |  |
| `MINIMUMVERSION` | String | yes |  |
| `FLOWCONTROLLEVEL` | UInt8 | yes |  |
| `HOSTDATA` | Custom | yes |  |
| `NACKCOUNTLAST1M5M10M` | UInt32 | yes |  |
| `NACKCOUNTTOTAL` | UInt32 |  | [NackStat](MA3-Enums#nackstat) |

## NetworkStations

Container with no properties of its own beyond the common ones. Its children are: [NetworkStation](MA3-Properties#networkstation).

## Notifications

Container with no properties of its own beyond the common ones. Its children are: [RDMAbsentNotification](MA3-Properties#rdmabsentnotification).

## NtpMonitor

Container with no properties of its own beyond the common ones.

## Object

Container with no properties of its own beyond the common ones.

## ObjectSelection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SELECTEDDATAPOOL` | Handle |  |  |
| `HANDLES` | Custom |  |  |
| `COLLECTEDINDEXES` | Custom | yes |  |
| `COLLECTEDBASE` | Handle | yes |  |
| `EXECCONFIGSEQUENCE` | Handle |  |  |
| `EXECCONFIGMACRO` | Handle |  |  |
| `EXECCONFIGVIEW` | Handle |  |  |
| `EXECCONFIGWORLD` | Handle |  |  |
| `EXECCONFIGGROUP` | Handle |  |  |
| `EXECCONFIGPRESET` | Handle |  |  |
| `EXECCONFIGPLUGIN` | Handle |  |  |
| `EXECCONFIGUSER` | Handle |  |  |
| `EXECCONFIGSOUND` | Handle |  |  |
| `EXECCONFIGSCREENCONFIG` | Handle |  |  |
| `EXECCONFIGTIMER` | Handle |  |  |
| `EXECCONFIGMASTER` | Handle |  |  |
| `EXECCONFIGSPEEDMASTER` | Handle |  |  |
| `EXECCONFIGPLAYBACKMASTER` | Handle |  |  |
| `EXECCONFIGSELECTEDMASTER` | Handle |  |  |
| `EXECCONFIGTIMINGMASTER` | Handle |  |  |
| `STOREINDEXBASE` | Custom |  |  |
| `LOCATED` | Handle |  |  |

## OSCBase

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ENABLEINPUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLEOUTPUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INTERFACE` | String |  |  |
| `PREFERREDIP` | Custom |  |  |

## OSCData

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `DESTINATIONIP` | Custom |  |  |
| `MODE` | UInt32 |  | [OSCMode](MA3-Enums#oscmode) |
| `PORT` | UInt16 |  |  |
| `PREFIX` | String |  |  |
| `DATAPOOL` | String |  |  |
| `PAGE` | String |  |  |
| `FADER` | String |  |  |
| `EXECUTORKNOB` | String |  |  |
| `KEY` | String |  |  |
| `FADERRANGE` | UInt16 |  |  |
| `RECEIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SEND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RECEIVECOMMAND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SENDCOMMAND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ECHOINPUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ECHOOUTPUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## Output

Container with no properties of its own beyond the common ones.

## OutputConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | UInt32 | yes | [UsbProductID](MA3-Enums#usbproductid) |
| `MODEA` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODEA` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRA` | UInt32 |  |  |
| `MERGEA` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOA` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTA` | UInt8 |  |  |
| `MODEB` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODEB` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRB` | UInt32 |  |  |
| `MERGEB` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOB` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTB` | UInt8 |  |  |
| `MODEC` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODEC` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRC` | UInt32 |  |  |
| `MERGEC` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOC` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTC` | UInt8 |  |  |
| `MODED` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODED` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRD` | UInt32 |  |  |
| `MERGED` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOD` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTD` | UInt8 |  |  |
| `MODEE` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODEE` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRE` | UInt32 |  |  |
| `MERGEE` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOE` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTE` | UInt8 |  |  |
| `MODEF` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODEF` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRF` | UInt32 |  |  |
| `MERGEF` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOF` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTF` | UInt8 |  |  |
| `MODEG` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODEG` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRG` | UInt32 |  |  |
| `MERGEG` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOG` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTG` | UInt8 |  |  |
| `MODEH` | UInt8 |  | [DmxState](MA3-Enums#dmxstate) |
| `FAILUREMODEH` | UInt16 |  | [FailureMode](MA3-Enums#failuremode) |
| `XLRH` | UInt32 |  |  |
| `MERGEH` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `PRIOH` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |
| `PORTH` | UInt8 |  |  |
| `SMPTEMODE` | UInt8 |  | [SMPTEMode](MA3-Enums#smptemode) |
| `SMPTETC` | UInt32 |  | [SignalSlot](MA3-Enums#signalslot) |
| `MIDITCMODE` | UInt8 |  | [MIDITCMode](MA3-Enums#miditcmode) |
| `MIDITC` | UInt32 |  | [SignalSlot](MA3-Enums#signalslot) |
| `MIDIDATAMODE` | UInt8 |  | [MIDIMode](MA3-Enums#midimode) |
| `MIDIOFFSET` | Int32 |  |  |
| `DCSTART` | UInt32 |  | [SignalOff](MA3-Enums#signaloff) |
| `XLRPORTCOUNT` | UInt32 |  |  |
| `DMXPORTDEFAULTDIRECTION` | UInt32 |  |  |
| `TIMECODEPORTSIN` | UInt16 |  |  |
| `TIMECODEPORTSOUT` | UInt16 |  |  |
| `DCIOPORTS` | UInt32 |  |  |
| `DIGITALIOPORTS` | UInt32 |  |  |
| `MIDICOUNT` | UInt32 |  |  |
| `USBDEVICEINDEX` | UInt32 |  |  |
| `USBDEVICETYPE` | UInt32 |  |  |

## OutputStation

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `TYPE` | UInt8 | yes | [HostSubType](MA3-Enums#hostsubtype) |
| `IP` | Custom |  |  |
| `MAC` | Custom |  |  |
| `ART-NETINTERFACE` | String |  |  |
| `SENDART-NETIFIDLEMASTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SACNINTERFACE` | String |  |  |
| `SENDSACNIFIDLEMASTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OSCINTERFACE` | String |  |  |
| `PSNINTERFACE` | String |  |  |
| `INMYSESSION` | UInt8 | yes | [YesNo](MA3-Enums#yesno) |
| `HOSTDATA` | Custom | yes |  |

## OutputStationCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEVICESINSESSION` | UInt8 | yes |  |

## OutputStations

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ACTION` | Action |  |  |
| `MYOUTPUTSTATION` | Handle | yes |  |

## Page

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `RENDERSTYLE` | UInt8 |  | [Render Style](MA3-Enums#render-style) |

## PagePoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## PagePoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Pages

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Parameters

Container with no properties of its own beyond the common ones.

## Part

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |
| `INPUTFILTER` | Handle |  |  |
| `CUEPART` | UInt32 |  | [CuePartMode](MA3-Enums#cuepartmode) |
| `TYPE` | String | yes |  |
| `USER` | String | yes |  |
| `FEATUREGROUP` | String | yes |  |
| `TRIGGER` | String | yes |  |
| `VALUESMODE` | UInt32 |  | [PresetValuesMode](MA3-Enums#presetvaluesmode) |
| `MAGIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETMODE` | UInt8 |  | [PresetModeWithoutDefault](MA3-Enums#presetmodewithoutdefault) |
| `STOREDDATA` | String | yes |  |
| `PRESETDATA` | Custom |  |  |
| `OWNDATAPRESENT` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROGRAMMERCOOKING` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `OWNNONCOOKEDDATAPRESENT` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  |  |
| `OFFFADE` | Int64Time |  |  |
| `RECIPETEMPLATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASERDELAYTOPHASE` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSYNC` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSPEEDMASTER` | Custom |  |  |
| `PHASERSPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `DEPENDENCIES` | Custom | yes |  |
| `REFERENCES` | Custom | yes |  |
| `MAXDEPTH` | UInt64 | yes |  |
| `CANCONVERTTOPHASERRECIPE` | Method |  |  |
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `ACTION` | Custom |  | [PresetActionToken](MA3-Enums#presetactiontoken) |
| `TRACKINGDISTANCE` | RelCueNumber |  |  |
| `DURATION` | Int64Time | yes |  |
| `PART` | UInt32 |  |  |
| `PHASERMORPH` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `CUEFADE` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEDELAY` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEINFADE` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEINDELAY` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEOUTFADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `CUEOUTDELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `SNAPDELAY` | Int64Time |  |  |
| `TRANSITION` | UInt8 |  | [TransitionType](MA3-Enums#transitiontype) |
| `INDIVIDUALTIMING` | UInt32 |  | [IndividualTiming](MA3-Enums#individualtiming) |
| `PRESET1FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET1DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET2FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET2DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET3FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET3DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET4FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET4DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET5FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET5DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET6FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET6DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET7FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET7DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET8FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET8DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET9FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET9DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET10FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET10DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET11FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET11DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET12FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET12DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET13FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET13DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET14FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET14DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET15FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET15DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET16FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET16DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `COMMANDDELAY` | Int64Time |  |  |
| `COMMANDENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `COMMAND` | String |  |  |
| `MIBMODE` | UInt8 |  | [MibMode](MA3-Enums#mibmode) |
| `MIBTARGET` | RelCueNumber |  |  |
| `MIBMULTISTEP` | UInt32 |  | [MibMultiStep](MA3-Enums#mibmultistep) |
| `MIBFADE` | Int64Time |  | [MibTiming](MA3-Enums#mibtiming) |
| `MIBDELAY` | Int64Time |  | [MibTiming](MA3-Enums#mibtiming) |
| `INDIVFADE` | Int64Time | yes |  |
| `INDIVDELAY` | Int64Time | yes |  |
| `INDIVDURATION` | Int64Time | yes |  |

## Patch

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `COUNTFIXTURES` | UInt32 | yes |  |
| `COUNTSUBFIXTURES` | UInt32 | yes |  |
| `COUNTRTCHANNELS` | UInt32 | yes |  |
| `COUNTUICHANNELS` | UInt32 | yes |  |
| `COUNTDMXMODES` | UInt64 | yes |  |
| `COUNTLOGICALCHANNELS` | UInt64 | yes |  |
| `RESETATTRIBDEFINITIONSTODEFAULT` | Method |  |  |
| `OPENPATCH` | Method |  |  |
| `CLOSEPATCH` | Method |  |  |

## Patch3dSelection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `AXISSYSTEM` | Int8 |  | [AxisSystem](MA3-Enums#axissystem) |
| `ROTATIONMODE` | Int8 |  | [RotationMode](MA3-Enums#rotationmode) |
| `LAYOUTTYPE` | Int8 |  | [LayoutType](MA3-Enums#layouttype) |
| `AXISGROUPTYPE` | Int8 |  | [AxisGroupType](MA3-Enums#axisgrouptype) |
| `ENCODERFUNCTION` | Int8 |  | [EncoderFunction](MA3-Enums#encoderfunction) |
| `ENCODERRESOLUTION3D` | Int8 |  | [EncoderResolution3d](MA3-Enums#encoderresolution3d) |
| `GRIDDIRECTION` | Int8 |  | NoName |
| `GRIDROWORDER` | Int8 |  | [RowOrder](MA3-Enums#roworder) |
| `GRIDCOLUMNORDER` | Int8 |  | [ColumnOrder](MA3-Enums#columnorder) |
| `COLUMNS` | Double |  |  |
| `ROWS` | Double |  |  |
| `COLUMNSINTERVAL` | Double |  |  |
| `ROWSINTERVAL` | Double |  |  |
| `STARTX` | Double |  |  |
| `LENGTHX` | Double |  |  |
| `STARTY` | Double |  |  |
| `LENGTHY` | Double |  |  |
| `STARTZ` | Double |  |  |
| `LENGTHZ` | Double |  |  |
| `RADIUSSTART` | Double |  |  |
| `RADIUSDELTA` | Double |  |  |
| `ANGLESTART` | Double |  |  |
| `ANGLERANGE` | Double |  |  |
| `ARRANGEONCHANGE` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `SENDCHANGESWHILEENCODEREVENT` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `COUNTTOTALSELECTED` | UInt32 | yes |  |
| `COUNTFULLYSELECTED` | UInt32 | yes |  |
| `SELECTEDATTRIBUTES` | Custom | yes |  |
| `SETUPMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LASTSELECTEDGROUP` | Handle | yes |  |

## PatchEditorSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `SHOWFILTERTOOLBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEXTENDEDCONDENSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSPLITVIEW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOW3DPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FLATFILTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FILTEROUTDMXLESS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FILTER` | Handle |  |  |
| `SELECTEDSTAGE` | UInt32 |  |  |
| `FILTERMASKVALUE` | UInt32 | yes |  |
| `SPLITFRAMESIZE` | Int16 |  |  |
| `SPLITFRAMESIZE3D` | Int16 |  |  |
| `SELECTEDSPLITVIEW` | UInt32 |  |  |
| `CHECKCOLUMNCONDENSEDFILTER` | Method |  |  |

## PatchFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TARGET` | Handle |  |  |
| `SETTINGS` | Handle |  |  |
| `ALLVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EMPTYVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CUSTOMENTRY3VISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLFILTERNAME` | String |  |  |
| `EMPTYFILTERNAME` | String |  |  |
| `CUSTOMENTRY3FILTERNAME` | String |  |  |

## PatchLiveSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `SHOWFILTERTOOLBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEXTENDEDCONDENSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSPLITVIEW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOW3DPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FLATFILTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FILTEROUTDMXLESS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FILTER` | Handle |  |  |
| `SELECTEDSTAGE` | UInt32 |  |  |
| `FILTERMASKVALUE` | UInt32 | yes |  |
| `SPLITFRAMESIZE` | Int16 |  |  |
| `SPLITFRAMESIZE3D` | Int16 |  |  |
| `SELECTEDSPLITVIEW` | UInt32 |  |  |
| `CHECKCOLUMNCONDENSEDFILTER` | Method |  |  |

## PatchRowFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MODE` | UInt8 |  | [GridContentFilterMode](MA3-Enums#gridcontentfiltermode) |

## PhaserRecipe

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |
| `INPUTFILTER` | Handle |  |  |
| `CUEPART` | UInt32 |  | [CuePartMode](MA3-Enums#cuepartmode) |
| `TYPE` | String | yes |  |
| `USER` | String | yes |  |
| `FEATUREGROUP` | String | yes |  |
| `TRIGGER` | String | yes |  |
| `VALUESMODE` | UInt32 |  | [PresetValuesMode](MA3-Enums#presetvaluesmode) |
| `MAGIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETMODE` | UInt8 |  | [PresetModeWithoutDefault](MA3-Enums#presetmodewithoutdefault) |
| `STOREDDATA` | String | yes |  |
| `PRESETDATA` | Custom |  |  |
| `OWNDATAPRESENT` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROGRAMMERCOOKING` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `OWNNONCOOKEDDATAPRESENT` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  |  |
| `OFFFADE` | Int64Time |  |  |
| `RECIPETEMPLATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASERDELAYTOPHASE` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSYNC` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSPEEDMASTER` | Custom |  |  |
| `PHASERSPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `DEPENDENCIES` | Custom | yes |  |
| `REFERENCES` | Custom | yes |  |
| `MAXDEPTH` | UInt64 | yes |  |
| `CANCONVERTTOPHASERRECIPE` | Method |  |  |
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `ACTION` | Custom |  | [PresetActionToken](MA3-Enums#presetactiontoken) |
| `SELECTION` | Handle |  |  |
| `SELECTIONMODE` | UInt8 |  | [StrictNormalMode](MA3-Enums#strictnormalmode) |
| `PRESET` | Handle |  |  |
| `MATRICKS` | Handle |  |  |
| `FILTER` | Handle |  |  |
| `GENERATOR` | Handle |  |  |
| `VALUES` | Handle |  |  |
| `EMPTYLASTCOOKING` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `FAILEDCOOKEDPART` | UInt32 | yes | [FailedCookedPart](MA3-Enums#failedcookedpart) |
| `ENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONFROMVALUE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SPEEDX` | Custom |  | [TimeRecipeSpeed](MA3-Enums#timerecipespeed) |
| `PHASEX` | Custom |  | [PhaseRangesValue](MA3-Enums#phaserangesvalue) |
| `FADEX` | Custom |  | [TimeSwapFade](MA3-Enums#timeswapfade) |
| `DELAYX` | Custom |  | [TimeSwapDelay](MA3-Enums#timeswapdelay) |
| `SPEEDY` | Custom |  | [TimeRecipeSpeed](MA3-Enums#timerecipespeed) |
| `PHASEY` | Custom |  | [PhaseRangesValue](MA3-Enums#phaserangesvalue) |
| `FADEY` | Custom |  | [TimeSwapFade](MA3-Enums#timeswapfade) |
| `DELAYY` | Custom |  | [TimeSwapDelay](MA3-Enums#timeswapdelay) |
| `SPEEDZ` | Custom |  | [TimeRecipeSpeed](MA3-Enums#timerecipespeed) |
| `PHASEZ` | Custom |  | [PhaseRangesValue](MA3-Enums#phaserangesvalue) |
| `FADEZ` | Custom |  | [TimeSwapFade](MA3-Enums#timeswapfade) |
| `DELAYZ` | Custom |  | [TimeSwapDelay](MA3-Enums#timeswapdelay) |
| `MEASURE` | Custom |  |  |
| `PLAYBACKNSHOT` | Custom |  |  |
| `PLAYBACKNSHOTVALUE` | UInt32 |  | [TimeNoneSwap](MA3-Enums#timenoneswap) |
| `PLAYBACKNSHOTSTAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKDIRECTION` | UInt32 |  | [PhaserRecipeDirection](MA3-Enums#phaserrecipedirection) |
| `PLAYBACKADAPTIVEMEASURE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKADAPTIVEWIDTH` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKXYROTATION` | UInt8 |  |  |
| `SHAPE` | Handle |  |  |
| `HAS` | String |  |  |
| `INDIVIDUAL` | String |  |  |

## PhaserRecipeFilterAttributeFake

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ATTRIBUTES` | Handle |  |  |
| `STEPS` | UInt8 |  |  |

## PhaserRecipeFilterAttributeStepFake

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ATTRIBUTES` | Handle |  |  |
| `SHAPE` | Handle |  |  |
| `PRESET` | Handle |  |  |
| `CURVE` | String |  | PredefinedPhaserStepCurves |
| `TRANSX` | Custom |  |  |
| `WIDTHX` | Custom |  |  |
| `ACCELX` | Custom |  |  |
| `DECELX` | Custom |  |  |
| `TRANSY` | Custom |  |  |
| `WIDTHY` | Custom |  |  |
| `ACCELY` | Custom |  |  |
| `DECELY` | Custom |  |  |
| `TRANSZ` | Custom |  |  |
| `WIDTHZ` | Custom |  |  |
| `ACCELZ` | Custom |  |  |
| `DECELZ` | Custom |  |  |
| `LINKSTEPS` | UInt8 |  | [Yes](MA3-Enums#yes) |
| `RAWVALUEABS` | Int32 |  | [PhaserRecipeValueSpecialsRaw](MA3-Enums#phaserrecipevaluespecialsraw) |
| `RAWVALUEREL` | Int32 |  | [PhaserRecipeValueSpecialsRaw](MA3-Enums#phaserrecipevaluespecialsraw) |
| `VALUEABSOLUTE` | Double |  |  |
| `VALUERELATIVE` | Double |  |  |
| `GETVALUESOURCE` | Method |  |  |
| `GETSTEP` | Method |  |  |

## PhaserRecipeGroupedByFilterAttributeFake

Container with no properties of its own beyond the common ones. Its children are: [PhaserRecipeFilterAttributeFake](MA3-Properties#phaserrecipefilterattributefake).

## PhaserRecipeStep

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `STEP` | String | yes |  |

## PhaserRecipeSteps

Container with no properties of its own beyond the common ones. Its children are: [PhaserRecipeStep](MA3-Properties#phaserrecipestep).

## PhaserRecipeValueSource

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ATTRIBUTES` | Handle |  |  |
| `SHAPE` | Handle |  |  |
| `PRESET` | Handle |  |  |
| `CURVE` | String |  | PredefinedPhaserStepCurves |
| `TRANSX` | Custom |  |  |
| `WIDTHX` | Custom |  |  |
| `ACCELX` | Custom |  |  |
| `DECELX` | Custom |  |  |
| `TRANSY` | Custom |  |  |
| `WIDTHY` | Custom |  |  |
| `ACCELY` | Custom |  |  |
| `DECELY` | Custom |  |  |
| `TRANSZ` | Custom |  |  |
| `WIDTHZ` | Custom |  |  |
| `ACCELZ` | Custom |  |  |
| `DECELZ` | Custom |  |  |
| `LINKSTEPS` | UInt8 |  | [Yes](MA3-Enums#yes) |
| `RAWVALUEABS` | Int32 |  | [PhaserRecipeValueSpecialsRaw](MA3-Enums#phaserrecipevaluespecialsraw) |
| `RAWVALUEREL` | Int32 |  | [PhaserRecipeValueSpecialsRaw](MA3-Enums#phaserrecipevaluespecialsraw) |
| `VALUEABSOLUTE` | Double |  |  |
| `VALUERELATIVE` | Double |  |  |

## PhaserSheetRowFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MODE` | UInt8 |  | [GridContentFilterMode](MA3-Enums#gridcontentfiltermode) |

## PhaserStepsPredefinedCurves

Container with no properties of its own beyond the common ones.

## PhysicalDescriptions

Container with no properties of its own beyond the common ones. Its children are: [Emitters](MA3-Properties#emitters), [CRIs](MA3-Properties#cris), [FTFilters](MA3-Properties#ftfilters), [PhysicalProperties](MA3-Properties#physicalproperties), [ColorSpaceCollect](MA3-Properties#colorspacecollect), [GamutCollect](MA3-Properties#gamutcollect).

## PhysicalProperties

Container with no properties of its own beyond the common ones. Its children are: [PhysicalPropertiesData](MA3-Properties#physicalpropertiesdata).

## PhysicalPropertiesData

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TEMPLOW` | Float |  |  |
| `TEMPHIGH` | Float |  |  |
| `WEIGHT` | Float |  |  |
| `LEGHEIGHT` | Float |  |  |

## PlaceHolder

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DISPLAYLEVEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEDINVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |

## PlaceHolderBase

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DISPLAYLEVEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEDINVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |

## PlaybackControlContent

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `FIXEDEXECUTORBLOCKCOUNT` | UInt8 |  |  |
| `SHOWLABELSBYDEFAULT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWEXECUTORSBYDEFAULT` | Bool |  | [YesNo](MA3-Enums#yesno) |

## PlaybackHardwareButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `TEXTLEFTCORNER` | String |  |  |
| `DRAWSHORTCUTINFO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EXECUTORINDEX` | UInt32 |  |  |
| `SPECIALEXECINDEX` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |

## PlaybackHardwareFader

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `KNOBTEXTURE` | Texture |  |  |
| `SLOTTEXTURE` | Texture |  |  |
| `UPPERTEXTURE` | Texture |  |  |
| `LOWERTEXTURE` | Texture |  |  |
| `ONOFFTEXTURE` | Texture |  |  |
| `BORDERTEXTURE` | Texture |  |  |
| `HEADLINETEXTURE` | Texture |  |  |
| `HEADLINECOLOR` | Handle |  |  |
| `KNOBCOLOR` | Handle |  |  |
| `KNOBCOLORFLASHEDUP` | Handle |  |  |
| `KNOBCOLORFLASHEDDOWN` | Handle |  |  |
| `SLOTCOLOR` | Handle |  |  |
| `UPPERCOLOR` | Handle |  |  |
| `LOWERCOLOR` | Handle |  |  |
| `ONCOLOR` | Handle |  |  |
| `OFFCOLOR` | Handle |  |  |
| `ALWAYSONCOLOR` | Handle |  |  |
| `DISABLEDCOLOR` | Handle |  |  |
| `BORDERCOLOR` | Handle |  |  |
| `INDICATORCOLOR` | Handle |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `HEADLINEDIMENSION` | Int16 |  |  |
| `BUTTONDIMENSION` | Int16 |  |  |
| `SLOTDIMENSION` | Int16 |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `SCROLLTYPE` | UInt8 |  | [ScrollType](MA3-Enums#scrolltype) |
| `MAXVALUE` | Int32 |  |  |
| `MINVALUE` | Int32 |  |  |
| `DRAWGRADIENT` | Bool |  |  |
| `USEDYNAMICINDICATORCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `RESETIFUNTARGETED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUE` | String | yes |  |
| `CHANGED` | Signal |  |  |
| `SET` | Action |  |  |
| `EXECUTORINDEX` | UInt32 |  |  |
| `SPECIALEXECINDEX` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |

## PlaybackHardwareMiniEncoder

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `INDICATORBACKTEXTURE` | Texture |  |  |
| `INDICATORTEXTURE` | Texture |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `MAXVALUE` | Int32 |  |  |
| `BACKCOLOR2` | Handle |  |  |
| `INDICATORBACK` | Handle |  |  |
| `BACKCOLORFLASHEDUP` | Handle |  |  |
| `BACKCOLORFLASHEDDOWN` | Handle |  |  |
| `EXECUTORINDEX` | UInt32 |  |  |
| `SPECIALEXECINDEX` | Int32 |  | [SpecialExecutor](MA3-Enums#specialexecutor) |

## PlaybackTable

Container with no properties of its own beyond the common ones.

## PlaybackViewExecutorBar

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `DEPENDSONLINKEDOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LINKEDOBJECT` | Handle |  |  |
| `LINKEDOBJECTCHANGED` | Signal |  |  |
| `EXECFROM` | UInt32 |  |  |
| `ONTITLECLICK` | Action |  |  |

## PlaybackWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `WINGID` | UInt8 |  | [WingID](MA3-Enums#wingid) |
| `ROW400` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `ROW300` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `ROW200` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `ROW100` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `LABELS` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `EXECUTORS` | UInt32 |  | [OnOff](MA3-Enums#onoff) |
| `PAGE` | UInt32 |  |  |
| `#SECTIONS` | UInt8 |  | [SectionCount](MA3-Enums#sectioncount) |
| `DISPLAYMODE` | UInt8 |  | [HardwareButtonDisplayMode](MA3-Enums#hardwarebuttondisplaymode) |

## PlaybackWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## PluginPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [PluginPoolAction](MA3-Enums#pluginpoolaction) |

## PluginPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PluginPreferences

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DISPLAYINDEX` | UInt32 |  | [DisplayIndex](MA3-Enums#displayindex) |

## PluginPreferencesCollect

Container with no properties of its own beyond the common ones. Its children are: [PluginPreferences](MA3-Properties#pluginpreferences).

## Plugins

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## Pool

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |

## PoolFiller

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `TEXTLEFTCORNER` | String |  |  |

## PoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## PoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PoolTitleContextButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `LOGOICON` | Texture |  |  |
| `LOGOICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `LOGOICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MOVESTART` | Signal |  |  |
| `MOVE` | Signal |  |  |
| `MOVEEND` | Signal |  |  |
| `GESTURECLICK` | Signal |  |  |
| `REACTTORECIPEEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `RECIPEEDITCOLOR` | Handle |  |  |

## PopupPlaceholder

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DISPLAYLEVEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEDINVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |

## Preset

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |
| `INPUTFILTER` | Handle |  |  |
| `CUEPART` | UInt32 |  | [CuePartMode](MA3-Enums#cuepartmode) |
| `TYPE` | String | yes |  |
| `USER` | String | yes |  |
| `FEATUREGROUP` | String | yes |  |
| `TRIGGER` | String | yes |  |
| `VALUESMODE` | UInt32 |  | [PresetValuesMode](MA3-Enums#presetvaluesmode) |
| `MAGIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETMODE` | UInt8 |  | [PresetModeWithoutDefault](MA3-Enums#presetmodewithoutdefault) |
| `STOREDDATA` | String | yes |  |
| `PRESETDATA` | Custom |  |  |
| `OWNDATAPRESENT` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROGRAMMERCOOKING` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `OWNNONCOOKEDDATAPRESENT` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  |  |
| `OFFFADE` | Int64Time |  |  |
| `RECIPETEMPLATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASERDELAYTOPHASE` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSYNC` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSPEEDMASTER` | Custom |  |  |
| `PHASERSPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `DEPENDENCIES` | Custom | yes |  |
| `REFERENCES` | Custom | yes |  |
| `MAXDEPTH` | UInt64 | yes |  |
| `CANCONVERTTOPHASERRECIPE` | Method |  |  |
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `ACTION` | Custom |  | [PresetActionToken](MA3-Enums#presetactiontoken) |

## PresetAllPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetAllPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetBar

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `DEPENDSONLINKEDOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LINKEDOBJECT` | Handle |  |  |
| `LINKEDOBJECTCHANGED` | Signal |  |  |
| `FADEENCODER` | Bool |  |  |
| `CONTEXT` | UInt8 |  | [EncoderBarContext](MA3-Enums#encoderbarcontext) |
| `FUNCTIONSELECTORCHANGED` | Action |  |  |
| `ENCODERREADOUTSELECTORCHANGED` | Action |  |  |

## PresetBeamPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetBeamPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetColorPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetColorPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetControlPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetControlPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetDimmerPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetDimmerPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetDynamicPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetDynamicPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetEditorSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `GROUPBYATTRIBUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWCONTEXTAREA` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGEPARTS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWACTIONBUTTONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFOCUSTONEXTCELL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEEDITORTABMATRICKS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEEDITORTABSHAPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGESTEPS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGERECIPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MAXIMIZECONTEXT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETREADOUTMODE` | Int8 |  | [RecipePresetReadoutMode](MA3-Enums#recipepresetreadoutmode) |
| `SPLITSIZE` | Int16 |  |  |
| `CONTEXTDATAPOOL` | Handle |  |  |

## PresetEncoderControl

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `ENCODERTYPE` | UInt8 |  | [EncoderType](MA3-Enums#encodertype) |
| `ENCODERRING` | UInt8 |  | [EncoderRing](MA3-Enums#encoderring) |
| `ROTATEICONCOLOR` | Handle |  |  |
| `DBGVALUEBACKCOLOR` | Handle |  |  |
| `DBGVALUETEXTCOLOR` | Handle |  |  |
| `ENCODERRESOLUTION` | Double |  |  |
| `CHECKFORSCREENENCODERS` | Bool |  |  |
| `CLI` | Bool |  |  |

## PresetFocusPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetFocusPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetGoboPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetGoboPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetPools

Container with no properties of its own beyond the common ones. Its children are: [Presets](MA3-Properties#presets).

## PresetPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetPositionPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetPositionPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Presets

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `INPUTFILTER` | Handle |  |  |
| `PRESETMODE` | UInt8 |  | [PresetModeWithoutDefault](MA3-Enums#presetmodewithoutdefault) |
| `CUEPART` | UInt32 |  | [CuePartMode](MA3-Enums#cuepartmode) |

## PresetShapersPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetShapersPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PresetSheetFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INCLUSIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BITS` | Custom |  |  |
| `PRESET` | Handle |  |  |

## PresetUpdates

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OBJECTLIST` | Custom |  |  |

## PresetVideoPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DISPLAYMODE` | UInt8 |  | [PresetDisplayMode](MA3-Enums#presetdisplaymode) |
| `ACTION` | UInt8 |  | [PresetAction](MA3-Enums#presetaction) |

## PresetVideoPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## PreviewSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `PRIMARYPREVIEWOBJECT` | Handle |  |  |
| `TRANSFERSELECTION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSFERPROGRAMMER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTART` | UInt64 |  | [PreviewAutoStart](MA3-Enums#previewautostart) |
| `AUTOUPDATE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CUEONLY` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `COPYSELECTION` | Action |  |  |
| `COPYPROGRAMMER` | Action |  |  |
| `COPYPLAYBACKS` | Action |  |  |
| `RESETPREVIEW` | Action |  |  |

## ProgLayer

Container with no properties of its own beyond the common ones.

## ProgLayers

Container with no properties of its own beyond the common ones. Its children are: [ProgLayer](MA3-Properties#proglayer).

## ProgPart

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `PART` | UInt32 |  |  |

## Programmer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELEASEFIRSTCUE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUECOMMAND` | UInt8 |  | [CueCommandMode](MA3-Enums#cuecommandmode) |
| `XFADEMODE` | UInt32 |  | [XFadeMode](MA3-Enums#xfademode) |
| `XFADERELOAD` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FREEZENSHOTATEND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SEQUMIB` | UInt8 |  | [MibEnableMode](MA3-Enums#mibenablemode) |
| `SEQUMIBMODE` | UInt8 |  | [MibModeSequence](MA3-Enums#mibmodesequence) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `WRAPAROUND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RESTARTMODE` | UInt8 |  | [SeqRestartMode](MA3-Enums#seqrestartmode) |
| `MASTERGOMODE` | UInt8 |  | [SeqMasterGoMode](MA3-Enums#seqmastergomode) |
| `SPEEDFROMRATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TRACKING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INCLUDELINKLASTGO` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `RATEMASTER` | Custom |  |  |
| `SPEEDMASTER` | Custom |  |  |
| `RATESCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `INPUTFILTER` | Handle |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `PREFERCUEAPPEARANCE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `CUEZEROMODE` | UInt8 |  | [CueZeroMode](MA3-Enums#cuezeromode) |

## ProgressButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CIRCLETEXTURE` | Texture |  |  |

## PropertyControl

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |

## PropertyInput

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |

## Protocols

Container with no properties of its own beyond the common ones. Its children are: [RDMFixtureType](MA3-Properties#rdmfixturetype).

## Proxy

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYPRESS` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `KEYUNPRESS` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `FADER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `FADERRANGELOW` | Int32 |  |  |
| `FADERRANGEHIGH` | Int32 |  |  |
| `ENCODER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `ENCODERRIGHT` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `ENCODERLEFT` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `KEYCOMMAND` | String |  |  |
| `KEYUNPRESSCOMMAND` | String |  |  |
| `KEYUNPRESSCOMBINED` | String |  |  |
| `ENCODERRIGHTCOMMAND` | String |  |  |
| `ENCODERLEFTCOMMAND` | String |  |  |
| `ENCODERRESOLUTIONFINE` | Int32 |  |  |
| `ENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `ENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYPRESS` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `MAKEYUNPRESS` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `MAENCODER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `MAENCODERRIGHT` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `MAENCODERLEFT` | Token |  | [AssignmentProgExecButtonTimeFunctions](MA3-Enums#assignmentprogexecbuttontimefunctions) |
| `MAKEYCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMBINED` | String |  |  |
| `MAENCODERRIGHTCOMMAND` | String |  |  |
| `MAENCODERLEFTCOMMAND` | String |  |  |
| `MAENCODERRESOLUTIONFINE` | Int32 |  |  |
| `MAENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `MAENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `PRIMARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `SECONDARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `EXEC` | Handle | yes |  |

## PSNProtocol

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OUT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `IN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `INTERFACE` | String |  |  |
| `PREFERREDIP` | Custom |  |  |

## PsrExtraData

Container with no properties of its own beyond the common ones. Its children are: [GoboImages](MA3-Properties#goboimages), [Meshes](MA3-Properties#meshes).

## Pult

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `PULTTYPE` | UInt8 | yes | [PultType](MA3-Enums#pulttype) |
| `LINKMAINCMDLINE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CMD` | Handle | yes |  |
| `MAINLOOPCOUNT` | UInt32 | yes |  |
| `RUNTEST` | Action |  |  |

## PultCollect

Container with no properties of its own beyond the common ones. Its children are: [Pult](MA3-Properties#pult).

## Quickey

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `CODE` | Int32 |  | [VirtualKeyCode](MA3-Enums#virtualkeycode) |

## QuickeyPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## QuickeyPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Quickeys

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `CLI` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## RDMAbsentNotification

Container with no properties of its own beyond the common ones.

## RDMData

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ENABLE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## RDMFixture

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `UID` | UInt64 | yes |  |
| `MANUFACTURER` | UInt16 | yes |  |
| `RDMFIXTURETYPE` | Handle | yes |  |
| `DMXPERSONALITY` | UInt64 |  |  |
| `DMXSTART` | UInt64 |  |  |
| `IDENTIFY` | UInt64 |  | [Yes](MA3-Enums#yes) |
| `PANINVERT` | UInt64 |  | [Yes](MA3-Enums#yes) |
| `TILTINVERT` | UInt64 |  | [Yes](MA3-Enums#yes) |
| `DEVICEHOURS` | UInt64 |  |  |
| `DISPLAYINVERT` | UInt64 |  | [RDMPidValueDisplayInvert](MA3-Enums#rdmpidvaluedisplayinvert) |
| `DISPLAYLEVEL` | UInt64 |  |  |
| `LAMPSTATE` | UInt64 |  | [RDMLampState](MA3-Enums#rdmlampstate) |
| `LAMPHOURS` | UInt64 |  |  |
| `LAMPSTRIKES` | UInt64 |  |  |
| `LAMPONMODE` | UInt64 |  | [RDMLampOnMode](MA3-Enums#rdmlamponmode) |
| `DEVICEPOWERCYCLES` | UInt64 |  |  |
| `PANTILTSWAP` | UInt64 |  | [Yes](MA3-Enums#yes) |
| `POWERSTATE` | UInt64 |  | [RDMPowerStateDefines](MA3-Enums#rdmpowerstatedefines) |
| `PROXIEDDEVICES` | UInt64 | yes |  |
| `RESETDEVICE` | UInt64 |  | [RDMPidValueResetDevice](MA3-Enums#rdmpidvalueresetdevice) |
| `FACTORYDEFAULTS` | UInt64 |  | [Yes](MA3-Enums#yes) |
| `FIXTURE` | Handle |  |  |
| `ACTIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## RDMFixtureType

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MANUFACTURER` | UInt16 |  | [RDMManufacturerId](MA3-Enums#rdmmanufacturerid) |
| `MANUFACTURERID` | String |  |  |
| `DEVICEMODELID` | String |  |  |
| `PRODUCTCATEGORY` | UInt16 | yes | [RDMProductCategory](MA3-Enums#rdmproductcategory) |
| `SOFTWAREID` | UInt32 | yes |  |
| `SOFTWAREVERSIONLABEL` | String | yes |  |

## RDMFixtureTypes

Container with no properties of its own beyond the common ones.

## RDMPort

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `UNIVERSEINDEX` | UInt64 | yes |  |

## RDMPorts

Container with no properties of its own beyond the common ones.

## RdmWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |

## RdmWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## RecipeEditor

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `RECIPEEDITING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NEEDSRECIPECLEANUP` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `TARGETRECIPES` | Custom |  |  |

## RecipeGridColumnConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTCOLUMNS` | Custom |  |  |
| `ALLOWADDCONTENT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWADDNEWLINE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWMERGECHILDREN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `USERCHANGEDSORTING` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSINVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `INITIALWHITEFILTER` | UInt32 |  |  |
| `MOVECOLUMNS` | Method |  |  |

## RecipeSheetSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `GROUPBYATTRIBUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWCONTEXTAREA` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGEPARTS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWACTIONBUTTONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFOCUSTONEXTCELL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEEDITORTABMATRICKS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEEDITORTABSHAPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGESTEPS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGERECIPE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MAXIMIZECONTEXT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETREADOUTMODE` | Int8 |  | [RecipePresetReadoutMode](MA3-Enums#recipepresetreadoutmode) |
| `SPLITSIZE` | Int16 |  |  |
| `CONTEXTDATAPOOL` | Handle |  |  |

## Relations

Container with no properties of its own beyond the common ones.

## ReleaseFile

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DESCRIPTION` | String |  |  |
| `VERSION` | String |  |  |
| `DATE` | String |  |  |
| `RELEASEFILEVERSION` | String |  |  |
| `HAVEUPDATE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## Remotes

Container with no properties of its own beyond the common ones. Its children are: [DCRemotes](MA3-Properties#dcremotes), [MIDIRemotes](MA3-Properties#midiremotes), [DmxRemotes](MA3-Properties#dmxremotes).

## RenderQualities

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## RenderQuality

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `MULTILEDBEAMMODE` | Int8 |  | [MultiLedBeamMode](MA3-Enums#multiledbeammode) |
| `BEAMMODE` | Int8 |  | [BeamMode](MA3-Enums#beammode) |
| `BEAMMODEPATCH` | Int8 |  | [BeamModePatch](MA3-Enums#beammodepatch) |
| `CULLMODE` | Int8 |  | [CullMode](MA3-Enums#cullmode) |
| `SHADOWMODE` | Int8 |  | [ShadowMode](MA3-Enums#shadowmode) |
| `GOBOMODE` | Int8 |  | [GoboMode](MA3-Enums#gobomode) |
| `RESOLUTIONSCALE3D` | Float |  |  |
| `RESOLUTIONSCALELIGHT` | Float |  |  |
| `DILUTIONSCALE` | Float |  |  |
| `NATIVECOLORS` | Float |  |  |
| `DILUTIONTYPE` | Int8 |  | [FalloffType](MA3-Enums#fallofftype) |
| `BODYQUALITY3D` | Int8 |  | [BodyQuality3d](MA3-Enums#bodyquality3d) |
| `BODYQUALITY3DPATCH` | Int8 |  | [BodyQuality3dPatch](MA3-Enums#bodyquality3dpatch) |
| `HAZEPARTICLEQUALITY` | Float |  |  |
| `HAZESCALE` | Float |  |  |
| `HAZEPARTICLESIZE` | Float |  |  |
| `HAZEBLEND` | Float |  |  |
| `HAZEANIMATIONSPEED` | Float |  |  |
| `HAZELAYERS` | UInt32 |  |  |
| `HAZEENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## ResizeCorner

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `RESIZESTART` | Signal |  |  |
| `RESIZEMOVE` | Signal |  |  |
| `RESIZEEND` | Signal |  |  |

## Revision

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TEXT` | String |  |  |
| `DATE` | Custom |  |  |
| `USERID` | UInt32 |  |  |
| `MODIFIEDBY` | String |  |  |

## Revisions

Container with no properties of its own beyond the common ones. Its children are: [Revision](MA3-Properties#revision).

## RTChannel

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FID` | UInt32 | yes |  |
| `IDTYPE` | UInt32 | yes |  |
| `CID` | UInt32 | yes |  |
| `CHANNELNAME` | String | yes |  |
| `DEFAULT` | UInt32 |  |  |
| `DEFAULTPRESET` | Handle |  |  |
| `HIGHLIGHT` | UInt32 |  |  |
| `HIGHLIGHTPRESET` | Handle |  |  |
| `LOWLIGHT` | UInt32 |  |  |
| `LOWLIGHTPRESET` | Handle |  |  |
| `COARSE` | Custom | yes | [Patched](MA3-Enums#patched) |
| `FINE` | Custom | yes | [Patched](MA3-Enums#patched) |
| `ULTRA` | Custom | yes | [Patched](MA3-Enums#patched) |
| `DMXCURVE` | UInt32 |  | [IgnoreFT](MA3-Enums#ignoreft) |

## RTChannels

Container with no properties of its own beyond the common ones. Its children are: [RTChannel](MA3-Properties#rtchannel).

## RunningPlaybacks

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SELECTEDPLAYBACKTYPE` | Int32 |  | [PlaybackType](MA3-Enums#playbacktype) |
| `SELECTEDMINE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## RunningPlaybacksSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MYPLAYBACKSONLY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHEETSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKSTOSHOW` | UInt32 |  | [PlaybacksToShow](MA3-Enums#playbackstoshow) |
| `HOLDLIST` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USER` | Handle |  |  |
| `SELECTEDDATAPOOL` | String |  |  |
| `SELECTMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TOUCHMODE` | UInt8 |  | [TouchMode](MA3-Enums#touchmode) |

## RunningPlaybacksSettingsCollect

Container with no properties of its own beyond the common ones.

## RunningPlaybacksSheetSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |

## sACN

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OUT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `IN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `INTERFACE` | String |  |  |
| `SETUPMODE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `OUTPUTDELAY` | UInt8 |  | [OutputDelay](MA3-Enums#outputdelay) |
| `PREFERREDIP` | Custom |  |  |
| `DATAVALID` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## sACNData

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ENABLED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  | [SacnDataMode](MA3-Enums#sacndatamode) |
| `DESTINATIONIP` | Custom |  |  |
| `LOCALUNIVERSE` | UInt16 |  |  |
| `AMOUNT` | UInt16 |  |  |
| `SACNUNIVERSE` | UInt16 |  |  |
| `PRIORITY` | UInt8 |  |  |
| `PREVIEWONLY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TTL` | UInt8 |  |  |
| `DELAY` | Float |  |  |
| `MERGEMODE` | UInt8 |  | [DMXMergeMode](MA3-Enums#dmxmergemode) |
| `INPUTPRIORITY` | UInt8 |  | [DmxPrio](MA3-Enums#dmxprio) |

## sACNDataCollect

Container with no properties of its own beyond the common ones. Its children are: [sACNData](MA3-Properties#sacndata).

## sACNDiscoveryCollect

Container with no properties of its own beyond the common ones.

## SampleStatusIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `ACTIVEICON` | Texture |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `INACTIVEICONCOLOR` | Handle |  |  |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOCALONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## ScreenConfig

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |

## ScreenConfigurations

Container with no properties of its own beyond the common ones. Its children are: [ScreenConfig](MA3-Properties#screenconfig).

## ScreenContent

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `SCREENCONTENTDISPLAY1` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY2` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY3` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY4` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY5` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY6` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY7` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTMASK` | UInt32 |  |  |
| `REQUESTEDW` | Int16 |  | [RequestedSize](MA3-Enums#requestedsize) |
| `REQUESTEDH` | Int16 |  | [RequestedSize](MA3-Enums#requestedsize) |

## ScreenContents

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## ScreenEncoder

Container with no properties of its own beyond the common ones. Its children are: [ScreenEncoderDirection](MA3-Properties#screenencoderdirection).

## ScreenEncoderBar

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `DEPENDSONLINKEDOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LINKEDOBJECT` | Handle |  |  |
| `LINKEDOBJECTCHANGED` | Signal |  |  |
| `FADEENCODER` | Bool |  |  |
| `CONTEXT` | UInt8 |  | [EncoderBarContext](MA3-Enums#encoderbarcontext) |

## ScreenEncoderControl

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `ENCODERTYPE` | UInt8 |  | [EncoderType](MA3-Enums#encodertype) |
| `ENCODERRING` | UInt8 |  | [EncoderRing](MA3-Enums#encoderring) |
| `ROTATEICONCOLOR` | Handle |  |  |
| `DBGVALUEBACKCOLOR` | Handle |  |  |
| `DBGVALUETEXTCOLOR` | Handle |  |  |
| `ENCODERRESOLUTION` | Double |  |  |
| `CHECKFORSCREENENCODERS` | Bool |  |  |
| `CLI` | Bool |  |  |
| `DIRECTION` | UInt8 |  | [ScrollType](MA3-Enums#scrolltype) |

## ScreenEncoderDirection

Container with no properties of its own beyond the common ones.

## ScribbleEdit

Container with no properties of its own beyond the common ones.

## Scribbles

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## ScrollBarButtonH

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |

## ScrollBarButtonV

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |

## ScrollBarH

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `SCROLLTARGET` | Handle |  |  |
| `SCROLLENTITY` | UInt8 |  | [ScrollParamEntity](MA3-Enums#scrollparamentity) |
| `SCROLLOPPOSITE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## ScrollBarV

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `SCROLLTARGET` | Handle |  |  |
| `SCROLLENTITY` | UInt8 |  | [ScrollParamEntity](MA3-Enums#scrollparamentity) |
| `SCROLLOPPOSITE` | Bool |  | [YesNo](MA3-Enums#yesno) |

## ScrollBox

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `PANSCROLLAREA` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PANSCROLL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `RESETCHILDRENSIZE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EXTERNSCROLLPOS` | Handle |  |  |

## ScrollContainer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |

## ScrollContainerPage

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `SCROLLACTION` | Action |  |  |

## SecureTexture

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |
| `TEXTURERECT` | Custom | yes |  |
| `TEXTUREINDEX` | Int16 | yes |  |

## SelectedPlaybackDisplay

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `TITLETEXTURE` | Texture |  |  |
| `HIGHLIGHTEXTURE` | Texture |  |  |

## Selection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `AXISSYSTEM` | Int8 |  | [AxisSystem](MA3-Enums#axissystem) |
| `ROTATIONMODE` | Int8 |  | [RotationMode](MA3-Enums#rotationmode) |
| `LAYOUTTYPE` | Int8 |  | [LayoutType](MA3-Enums#layouttype) |
| `AXISGROUPTYPE` | Int8 |  | [AxisGroupType](MA3-Enums#axisgrouptype) |
| `ENCODERFUNCTION` | Int8 |  | [EncoderFunction](MA3-Enums#encoderfunction) |
| `ENCODERRESOLUTION3D` | Int8 |  | [EncoderResolution3d](MA3-Enums#encoderresolution3d) |
| `GRIDDIRECTION` | Int8 |  | [Enums](MA3-Enums#enums) |
| `GRIDROWORDER` | Int8 |  | [RowOrder](MA3-Enums#roworder) |
| `GRIDCOLUMNORDER` | Int8 |  | [ColumnOrder](MA3-Enums#columnorder) |
| `COLUMNS` | Double |  |  |
| `ROWS` | Double |  |  |
| `COLUMNSINTERVAL` | Double |  |  |
| `ROWSINTERVAL` | Double |  |  |
| `STARTX` | Double |  |  |
| `LENGTHX` | Double |  |  |
| `STARTY` | Double |  |  |
| `LENGTHY` | Double |  |  |
| `STARTZ` | Double |  |  |
| `LENGTHZ` | Double |  |  |
| `RADIUSSTART` | Double |  |  |
| `RADIUSDELTA` | Double |  |  |
| `ANGLESTART` | Double |  |  |
| `ANGLERANGE` | Double |  |  |
| `ARRANGEONCHANGE` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `SENDCHANGESWHILEENCODEREVENT` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `COUNTTOTALSELECTED` | UInt32 | yes |  |
| `COUNTFULLYSELECTED` | UInt32 | yes |  |
| `SELECTEDATTRIBUTES` | Custom | yes |  |
| `SETUPMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LASTSELECTEDGROUP` | Handle | yes |  |

## SelectionIndicatorButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `XYZTEXTCOLOR` | Handle |  |  |

## SelectionViewSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `GRIDLINES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TOOLBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MATRICKSTRANSFORMATION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CENTERLINEX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CENTERLINEY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSCROLL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FONTSIZE` | Int32 |  | [SelectionViewFontSize](MA3-Enums#selectionviewfontsize) |

## SelectionViewSettingsCollect

Container with no properties of its own beyond the common ones.

## SensorStatusIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `ACTIVEICON` | Texture |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `INACTIVEICONCOLOR` | Handle |  |  |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOCALONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SENSORTEXTURE` | Texture |  |  |
| `SENSORCOLOR` | Handle |  |  |
| `WARNINGCOLOR` | Handle |  |  |
| `PEEKCOLOR` | Handle |  |  |

## Sequence

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `CURRENTCUE` | Handle | yes |  |
| `LOADEDCUE` | Handle | yes |  |
| `TYPE` | String | yes |  |
| `CUENO` | String | yes |  |
| `CUENAME` | String | yes |  |
| `TRIGGER` | String | yes |  |
| `USER` | String | yes |  |
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELEASEFIRSTCUE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUECOMMAND` | UInt8 |  | [CueCommandMode](MA3-Enums#cuecommandmode) |
| `XFADEMODE` | UInt32 |  | [XFadeMode](MA3-Enums#xfademode) |
| `XFADERELOAD` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FREEZENSHOTATEND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SEQUMIB` | UInt8 |  | [MibEnableMode](MA3-Enums#mibenablemode) |
| `SEQUMIBMODE` | UInt8 |  | [MibModeSequence](MA3-Enums#mibmodesequence) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `WRAPAROUND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RESTARTMODE` | UInt8 |  | [SeqRestartMode](MA3-Enums#seqrestartmode) |
| `MASTERGOMODE` | UInt8 |  | [SeqMasterGoMode](MA3-Enums#seqmastergomode) |
| `SPEEDFROMRATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TRACKING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INCLUDELINKLASTGO` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `RATEMASTER` | Custom |  |  |
| `SPEEDMASTER` | Custom |  |  |
| `RATESCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `INPUTFILTER` | Handle |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `PREFERCUEAPPEARANCE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `CUEZEROMODE` | UInt8 |  | [CueZeroMode](MA3-Enums#cuezeromode) |
| `ACTION` | Custom |  | [SequenceActionToken](MA3-Enums#sequenceactiontoken) |
| `TIMINGGOTO` | Int64Time |  | [TimeDefault](MA3-Enums#timedefault) |
| `TIMINGGOBACK` | Int64Time |  | [TimeDefault](MA3-Enums#timedefault) |
| `TIMINGGOFAST` | Int64Time |  | [TimeDefault](MA3-Enums#timedefault) |
| `TIMINGGOBACKFAST` | Int64Time |  | [TimeDefault](MA3-Enums#timedefault) |

## SequencePoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [SequenceAction](MA3-Enums#sequenceaction) |

## SequencePoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Sequences

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## SequenceSheetColumnFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INCLUSIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BITS` | Custom |  |  |

## SequenceSheetRowFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MODE` | UInt8 |  | [GridContentFilterMode](MA3-Enums#gridcontentfiltermode) |

## SequenceSheetSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `SHOWMASKTOOLBAR` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `MASK1` | Handle |  |  |
| `MASK2` | Handle |  |  |
| `MASK3` | Handle |  |  |
| `MASK4` | Handle |  |  |
| `MASK5` | Handle |  |  |
| `MASK6` | Handle |  |  |
| `MASK7` | Handle |  |  |
| `MASK8` | Handle |  |  |
| `MASK9` | Handle |  |  |
| `MASK10` | Handle |  |  |
| `MASK11` | Handle |  |  |
| `MASK12` | Handle |  |  |
| `MASK13` | Handle |  |  |
| `MASK14` | Handle |  |  |
| `MASK15` | Handle |  |  |
| `MASK16` | Handle |  |  |
| `MASKLISTINDEX` | Int8 |  |  |
| `LINKCALLEDMASK` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `LINKSELECTEDMASK` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `MASKDISABLED` | UInt16 |  | [YesNo](MA3-Enums#yesno) |
| `FIXEDTARGET` | Handle |  |  |
| `LINKTYPE` | UInt8 |  | [SequenceLinkType](MA3-Enums#sequencelinktype) |
| `SHOWSTEPS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SEQUENCEPLAYBACKSTATUS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SEQUENCESETTINGS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CUESETTINGS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CUETIMING` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MIBSETTINGS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PRESETTIMING` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `COMPRESSEDTIMING` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CMD` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOOPS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRACKSHEET` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `STEP` | UInt8 |  |  |
| `LINEHEIGHT` | UInt8 |  | [LineHeights](MA3-Enums#lineheights) |
| `READOUT` | Int8 |  | [ValueReadoutModeAuto](MA3-Enums#valuereadoutmodeauto) |
| `SPEED` | Int8 |  | [SpeedReadoutModeAuto](MA3-Enums#speedreadoutmodeauto) |
| `PRESETREADOUT` | Int8 |  | [PresetReadoutModeAuto](MA3-Enums#presetreadoutmodeauto) |
| `RECIPEPRESETREADOUT` | Int8 |  | [RecipePresetReadoutMode](MA3-Enums#recipepresetreadoutmode) |
| `CHANNELSETREADOUT` | UInt8 |  | [ChannelSetReadoutMode](MA3-Enums#channelsetreadoutmode) |
| `LAYER` | Int8 |  | [TrackLayerAuto](MA3-Enums#tracklayerauto) |
| `FEATURESORT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FIXTURESORT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLAYERTOOLBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSCROLL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEONLY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `COUNTDOWN` | UInt32 |  | [SequenceCountdown](MA3-Enums#sequencecountdown) |
| `SHOWRECIPES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWNOTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FEATUREGRAPHIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TESTCOMMAND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWNAMEFIELD` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEPARTAPPEARANCE` | UInt32 |  | [CuePartAppearance](MA3-Enums#cuepartappearance) |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormatDefault](MA3-Enums#frameformatdefault) |
| `COLORMODE` | Int8 |  | [ColorDisplayModeAuto](MA3-Enums#colordisplaymodeauto) |
| `SPLITSIZE` | Int16 |  |  |

## SequenceSheetSettingsCollect

Container with no properties of its own beyond the common ones.

## Session

Container with no properties of its own beyond the common ones.

## Sessions

Container with no properties of its own beyond the common ones. Its children are: [Session](MA3-Properties#session).

## Shader

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |
| `MACROS` | String |  |  |
| `TYPE` | Int32 |  | [DGShaderTypes](MA3-Enums#dgshadertypes) |

## ShaderProgram

Container with no properties of its own beyond the common ones. Its children are: [Shader](MA3-Properties#shader).

## ShaderProgramCollect

Container with no properties of its own beyond the common ones. Its children are: [ShaderProgram](MA3-Properties#shaderprogram).

## Shape

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |
| `INPUTFILTER` | Handle |  |  |
| `CUEPART` | UInt32 |  | [CuePartMode](MA3-Enums#cuepartmode) |
| `TYPE` | String | yes |  |
| `USER` | String | yes |  |
| `FEATUREGROUP` | String | yes |  |
| `TRIGGER` | String | yes |  |
| `VALUESMODE` | UInt32 |  | [PresetValuesMode](MA3-Enums#presetvaluesmode) |
| `MAGIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETMODE` | UInt8 |  | [PresetModeWithoutDefault](MA3-Enums#presetmodewithoutdefault) |
| `STOREDDATA` | String | yes |  |
| `PRESETDATA` | Custom |  |  |
| `OWNDATAPRESENT` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROGRAMMERCOOKING` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `OWNNONCOOKEDDATAPRESENT` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  |  |
| `OFFFADE` | Int64Time |  |  |
| `RECIPETEMPLATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASERDELAYTOPHASE` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSYNC` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSPEEDMASTER` | Custom |  |  |
| `PHASERSPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `DEPENDENCIES` | Custom | yes |  |
| `REFERENCES` | Custom | yes |  |
| `MAXDEPTH` | UInt64 | yes |  |
| `CANCONVERTTOPHASERRECIPE` | Method |  |  |
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `ACTION` | Custom |  | [PresetActionToken](MA3-Enums#presetactiontoken) |

## ShapePoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## ShapePoolSettingsCollect

Container with no properties of its own beyond the common ones.

## ShaperWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `VIEWMODE` | UInt8 |  | [ShaperViewMode](MA3-Enums#shaperviewmode) |
| `BARMODE` | UInt8 |  | [ShaperBarMode](MA3-Enums#shaperbarmode) |
| `CONTROLMODE` | UInt8 |  | [ShaperControlMode](MA3-Enums#shapercontrolmode) |
| `LINKMODE` | UInt8 |  | [ShaperEncoderLinkMode](MA3-Enums#shaperencoderlinkmode) |
| `MINIFADERSMODE` | UInt8 |  | [MiniFadersMode](MA3-Enums#minifadersmode) |
| `SHOWPOV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOPOV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWRESETBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWMIRRORBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RESETBLADE` | Action |  |  |
| `RESETROTATION` | Action |  |  |
| `RESETPOV` | Action |  |  |
| `RESETSHAPER` | Action |  |  |
| `RESETALLBLADES` | Action |  |  |
| `MIRRORBLADES13` | Action |  |  |
| `MIRRORBLADES24` | Action |  |  |
| `MIRRORROTATION` | Action |  |  |

## Shapes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## ShapeSheetSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `GROUPBYATTRIBUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWALLATTRIBUTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSTEPVALUES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MINIMUMSTEPWIDTH` | Int16 |  |  |
| `TAB` | UInt32 |  |  |

## ShowData

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `MEMORYLIMIT` | Int64 |  |  |
| `PARAMETERCOUNT` | UInt32 | yes |  |

## ShowDataMemoryStatusIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `ACTIVEICON` | Texture |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `INACTIVEICONCOLOR` | Handle |  |  |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOCALONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## ShowDeletedData

Container with no properties of its own beyond the common ones.

## ShowMetaData

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DESCRIPTION` | String |  |  |
| `SHOWSHOWHISTORY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## ShowMetaDataCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SHOWDESTINATION` | Handle |  |  |

## ShowMoreButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |

## ShowSettings

Container with no properties of its own beyond the common ones. Its children are: [DefaultPlaybackSettings](MA3-Properties#defaultplaybacksettings), [GlobalSettings](MA3-Properties#globalsettings), [MidiSettings](MA3-Properties#midisettings), [SoundSettings](MA3-Properties#soundsettings), [TimecodeStatuses](MA3-Properties#timecodestatuses), [Variables](MA3-Properties#variables), [AddonVariables](MA3-Properties#addonvariables), [ShowMetaData](MA3-Properties#showmetadata), [ShowDeletedData](MA3-Properties#showdeleteddata), [ScreenEncoder](MA3-Properties#screenencoder).

## ShowVKButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |

## Slot

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `APPEARANCE` | Handle |  |  |
| `COLOR` | Custom |  |  |
| `IMAGEMODE` | UInt8 |  | [ImageBackGroundMode](MA3-Enums#imagebackgroundmode) |
| `IMAGER` | UInt8 |  |  |
| `IMAGEG` | UInt8 |  |  |
| `IMAGEB` | UInt8 |  |  |
| `IMAGEALPHA` | UInt8 |  |  |
| `IMAGERGBA` | String |  |  |
| `BACKR` | UInt8 |  |  |
| `BACKG` | UInt8 |  |  |
| `BACKB` | UInt8 |  |  |
| `BACKALPHA` | UInt8 |  |  |
| `BACKRGBA` | String |  |  |
| `MEDIAFILENAME` | String |  |  |
| `IMAGEROTATION` | UInt8 |  | [ImageRotation](MA3-Enums#imagerotation) |
| `IMAGEMIRROR` | UInt8 |  | [ImageMirror](MA3-Enums#imagemirror) |
| `CREATEDBY` | UInt8 |  | [CreateBy](MA3-Enums#createby) |
| `IPX` | Int16 |  |  |
| `IPY` | Int16 |  |  |
| `IPW` | Int16 |  |  |
| `IPH` | Int16 |  |  |
| `IMAGE` | Handle |  |  |
| `ANIMATIONSYSTEMP1` | Custom |  |  |
| `ANIMATIONSYSTEMP2` | Custom |  |  |
| `ANIMATIONSYSTEMP3` | Custom |  |  |
| `ANIMATIONSYSTEMRADIUS` | Float |  |  |
| `FILTER` | Handle |  |  |

## SmartViewPool

Container with no properties of its own beyond the common ones.

## SmartViewSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## SmartViewSettingsCollect

Container with no properties of its own beyond the common ones.

## SoftwareVersions

Container with no properties of its own beyond the common ones.

## SoundChannel

Container with no properties of its own beyond the common ones.

## SoundChannels

Container with no properties of its own beyond the common ones. Its children are: [SoundChannel](MA3-Properties#soundchannel).

## SoundPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [SoundPoolAction](MA3-Enums#soundpoolaction) |

## SoundPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Sounds

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## SoundSettings

Container with no properties of its own beyond the common ones.

## Space

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `COLOR` | Custom |  |  |
| `FIXTURECOUNT` | UInt32 | yes |  |
| `MINX` | FloatLength |  |  |
| `MAXX` | FloatLength |  |  |
| `MINY` | FloatLength |  |  |
| `MAXY` | FloatLength |  |  |
| `MINZ` | FloatLength |  |  |
| `MAXZ` | FloatLength |  |  |

## Spaces

Container with no properties of its own beyond the common ones. Its children are: [Space](MA3-Properties#space).

## SpecialExecSection

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `EXECBARTODRAW` | UInt32 |  | [None](MA3-Enums#none) |
| `FIRSTROW` | UInt32 |  |  |
| `LASTROW` | UInt32 |  |  |

## SpecialExecutor

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `KEYPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `KEYUNPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `FADER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `FADERRANGELOW` | Int32 |  |  |
| `FADERRANGEHIGH` | Int32 |  |  |
| `ENCODER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `ENCODERRIGHT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `ENCODERLEFT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `KEYCOMMAND` | String |  |  |
| `KEYUNPRESSCOMMAND` | String |  |  |
| `KEYUNPRESSCOMBINED` | String |  |  |
| `ENCODERRIGHTCOMMAND` | String |  |  |
| `ENCODERLEFTCOMMAND` | String |  |  |
| `ENCODERRESOLUTIONFINE` | Int32 |  |  |
| `ENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `ENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `KEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAKEYUNPRESS` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAENCODER` | Token |  | [AssignmentFaderFunctionsMasterOnly](MA3-Enums#assignmentfaderfunctionsmasteronly) |
| `MAENCODERRIGHT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAENCODERLEFT` | Token |  | [AssignmentButtonFunctionsSequence](MA3-Enums#assignmentbuttonfunctionssequence) |
| `MAKEYCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMMAND` | String |  |  |
| `MAKEYUNPRESSCOMBINED` | String |  |  |
| `MAENCODERRIGHTCOMMAND` | String |  |  |
| `MAENCODERLEFTCOMMAND` | String |  |  |
| `MAENCODERRESOLUTIONFINE` | Int32 |  |  |
| `MAENCODERRESOLUTIONNORMAL` | Int32 |  |  |
| `MAENCODERINVERT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTADDEXECUTOR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAKEYUNPRESSUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERRIGHTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `MAENCODERLEFTUSECUSTOMCOMMAND` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `PRIMARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `SECONDARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `EXEC` | Handle | yes |  |
| `WIDTH` | UInt8 |  |  |
| `HEIGHT` | UInt8 |  |  |
| `ISXKEY` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `FIX` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `OBJECT` | Handle |  |  |
| `EXECUTORCONFIGURATION` | Handle |  |  |
| `RENDERSTYLE` | UInt8 |  | [Render Style](MA3-Enums#render-style) |
| `TOTALPRIMARYASSIGNMENTCHANGED` | UInt32 | yes |  |
| `TOTALSECONDARYASSIGNMENTCHANGED` | UInt32 | yes |  |

## SpecialExecutorDisplay

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `TITLETEXTURE` | Texture |  |  |
| `HIGHLIGHTEXTURE` | Texture |  |  |

## SpecialExecutorPages

Container with no properties of its own beyond the common ones. Its children are: [SpecialExecutors](MA3-Properties#specialexecutors).

## SpecialExecutors

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `RENDERSTYLE` | UInt8 |  | [Render Style](MA3-Enums#render-style) |

## SpecialWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `COLORPICKERSETTINGS` | Custom | yes |  |
| `SHAPERWINDOWSETTINGS` | Custom | yes |  |
| `REMEMBEREDTAB` | UInt8 |  | [SpecialWindowRememberedTab](MA3-Enums#specialwindowrememberedtab) |
| `SHOWTABS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LINKTOENCODERBANK` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## SpecialWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## Stage

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `POSX` | DoubleLength |  |  |
| `POSY` | DoubleLength |  |  |
| `POSZ` | DoubleLength |  |  |
| `ROTX` | DoubleAngleDegree |  |  |
| `ROTY` | DoubleAngleDegree |  |  |
| `ROTZ` | DoubleAngleDegree |  |  |
| `MINX` | FloatLength |  |  |
| `MAXX` | FloatLength |  |  |
| `MINY` | FloatLength |  |  |
| `MAXY` | FloatLength |  |  |
| `MINZ` | FloatLength |  |  |
| `MAXZ` | FloatLength |  |  |
| `APPEARANCERIGHT` | Handle |  |  |
| `APPEARANCELEFT` | Handle |  |  |
| `APPEARANCEFRONT` | Handle |  |  |
| `APPEARANCEBACK` | Handle |  |  |
| `APPEARANCETOP` | Handle |  |  |
| `APPEARANCEBOTTOM` | Handle |  |  |

## StageElement

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SPACEFLOOR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `P1X` | Float |  |  |
| `P1Y` | Float |  |  |
| `P1Z` | Float |  |  |
| `P2X` | Float |  |  |
| `P2Y` | Float |  |  |
| `P2Z` | Float |  |  |
| `P3X` | Float |  |  |
| `P3Y` | Float |  |  |
| `P3Z` | Float |  |  |
| `P4X` | Float |  |  |
| `P4Y` | Float |  |  |
| `P4Z` | Float |  |  |

## Stages

Container with no properties of its own beyond the common ones. Its children are: [Stage](MA3-Properties#stage).

## StandardRecipe

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |
| `INPUTFILTER` | Handle |  |  |
| `CUEPART` | UInt32 |  | [CuePartMode](MA3-Enums#cuepartmode) |
| `TYPE` | String | yes |  |
| `USER` | String | yes |  |
| `FEATUREGROUP` | String | yes |  |
| `TRIGGER` | String | yes |  |
| `VALUESMODE` | UInt32 |  | [PresetValuesMode](MA3-Enums#presetvaluesmode) |
| `MAGIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETMODE` | UInt8 |  | [PresetModeWithoutDefault](MA3-Enums#presetmodewithoutdefault) |
| `STOREDDATA` | String | yes |  |
| `PRESETDATA` | Custom |  |  |
| `OWNDATAPRESENT` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROGRAMMERCOOKING` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `OWNNONCOOKEDDATAPRESENT` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 |  |  |
| `OFFFADE` | Int64Time |  |  |
| `RECIPETEMPLATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PHASERDELAYTOPHASE` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSYNC` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `PHASERSPEEDMASTER` | Custom |  |  |
| `PHASERSPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `DEPENDENCIES` | Custom | yes |  |
| `REFERENCES` | Custom | yes |  |
| `MAXDEPTH` | UInt64 | yes |  |
| `CANCONVERTTOPHASERRECIPE` | Method |  |  |
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `ACTION` | Custom |  | [PresetActionToken](MA3-Enums#presetactiontoken) |
| `SELECTION` | Handle |  |  |
| `SELECTIONMODE` | UInt8 |  | [StrictNormalMode](MA3-Enums#strictnormalmode) |
| `PRESET` | Handle |  |  |
| `MATRICKS` | Handle |  |  |
| `FILTER` | Handle |  |  |
| `GENERATOR` | Handle |  |  |
| `VALUES` | Handle |  |  |
| `EMPTYLASTCOOKING` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `FAILEDCOOKEDPART` | UInt32 | yes | [FailedCookedPart](MA3-Enums#failedcookedpart) |
| `ENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONFROMVALUE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SPEEDX` | Custom |  | [TimeRecipeSpeed](MA3-Enums#timerecipespeed) |
| `PHASEX` | Custom |  | [PhaseRangesValue](MA3-Enums#phaserangesvalue) |
| `FADEX` | Custom |  | [TimeSwapFade](MA3-Enums#timeswapfade) |
| `DELAYX` | Custom |  | [TimeSwapDelay](MA3-Enums#timeswapdelay) |
| `SPEEDY` | Custom |  | [TimeRecipeSpeed](MA3-Enums#timerecipespeed) |
| `PHASEY` | Custom |  | [PhaseRangesValue](MA3-Enums#phaserangesvalue) |
| `FADEY` | Custom |  | [TimeSwapFade](MA3-Enums#timeswapfade) |
| `DELAYY` | Custom |  | [TimeSwapDelay](MA3-Enums#timeswapdelay) |
| `SPEEDZ` | Custom |  | [TimeRecipeSpeed](MA3-Enums#timerecipespeed) |
| `PHASEZ` | Custom |  | [PhaseRangesValue](MA3-Enums#phaserangesvalue) |
| `FADEZ` | Custom |  | [TimeSwapFade](MA3-Enums#timeswapfade) |
| `DELAYZ` | Custom |  | [TimeSwapDelay](MA3-Enums#timeswapdelay) |

## StationSettings

Container with no properties of its own beyond the common ones. Its children are: [TimeConfig](MA3-Properties#timeconfig), [LocalSettings](MA3-Properties#localsettings), [DefaultDisplayPositionsCollect](MA3-Properties#defaultdisplaypositionscollect), [DeskLightsCollect](MA3-Properties#desklightscollect), [DisplaySurfaces](MA3-Properties#displaysurfaces).

## StatusArea

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `DIRECTION` | UInt8 |  | [AutoLayoutScrollType](MA3-Enums#autolayoutscrolltype) |
| `GROUPEDCELLSCOUNT` | UInt32 |  | [CellGrouping](MA3-Enums#cellgrouping) |
| `SIDESIZE` | Int16 |  | [ALSideSizeSpecial](MA3-Enums#alsidesizespecial) |
| `MINCELLSIZE` | Int16 |  |  |
| `ONLYVISIBLE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INVERTED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRYAVOIDZEROES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRYFITMAINIFCONTENTDRIVEN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TRYFITINTOSECONDARY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATORSUPPORT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MODIFYTEXTURELAYOUT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHILDRENFILLPOLICY` | Int32 |  | [ChildrenFillPolicy](MA3-Enums#childrenfillpolicy) |

## StatusCenter

Container with no properties of its own beyond the common ones. Its children are: [StatusCenterEntry](MA3-Properties#statuscenterentry).

## StatusCenterEntry

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CATEGORY` | UInt16 | yes | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `VISIBILITY` | UInt8 |  | [GE_StatusVisibility](MA3-Enums#ge-statusvisibility) |
| `SOURCE` | UInt8 |  | [GE_StatusSource](MA3-Enums#ge-statussource) |
| `BLINK` | UInt8 |  | [GE_StatusBlink](MA3-Enums#ge-statusblink) |
| `LOCALONLY` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `CANBLINK` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `STATUSVISIBILITYMASK` | UInt8 |  |  |

## StatusCenterSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |

## StatusIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `ACTIVEICON` | Texture |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `INACTIVEICONCOLOR` | Handle |  |  |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOCALONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## StatusScroller

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `PANSCROLLAREA` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PANSCROLL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `RESETCHILDRENSIZE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EXTERNSCROLLPOS` | Handle |  |  |

## Storage

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SAVEDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYREMOTE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FILTERRULES` | Custom | yes |  |

## StorePreferences

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CHANNELFILTER` | UInt8 |  | [ChannelFilterMode](MA3-Enums#channelfiltermode) |
| `STORELOOK` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STOREMODE` | Int8 |  | [StoremodeRadio](MA3-Enums#storemoderadio) |
| `UPDATEMODEPRESETS` | UInt8 |  | [Update](MA3-Enums#update) |
| `STORESOURCE` | UInt8 |  | [StoreSource](MA3-Enums#storesource) |
| `UPDATEMODECUES` | UInt8 |  | [Update](MA3-Enums#update) |
| `STOREEMBEDDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STOREMATRICKS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STORESCREENSHOT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETINPUTFILTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `UPDATEINPUTFILTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `UPDATECUEONLY` | UInt32 |  | [CueOnly](MA3-Enums#cueonly) |
| `RECIPESTOREMODE` | UInt32 |  | [RecipeStoreMode](MA3-Enums#recipestoremode) |
| `KEEPACTIVATION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEONLY` | UInt32 |  | [CueOnly](MA3-Enums#cueonly) |
| `TRACKINGSHIELD` | UInt32 |  | [TrackingShield](MA3-Enums#trackingshield) |
| `GRIDMERGEMODE` | UInt32 |  | [GridMergeMode](MA3-Enums#gridmergemode) |
| `PRESETMODE` | UInt8 |  | [PresetModeDefault](MA3-Enums#presetmodedefault) |
| `UPDATEPRESETMODE` | UInt8 |  | [PresetModeDefault](MA3-Enums#presetmodedefault) |
| `COPYMODE` | Int8 |  | [StoremodeRadio](MA3-Enums#storemoderadio) |
| `COPYCUEONLY` | UInt32 |  | [CopyCueOnly](MA3-Enums#copycueonly) |
| `COPYTRACKINGSHIELD` | UInt32 |  | [TrackingShield](MA3-Enums#trackingshield) |
| `COPYCUESRC` | UInt32 |  | [CueCopySrc](MA3-Enums#cuecopysrc) |
| `COPYCUEDST` | UInt32 |  | [CueCopyDst](MA3-Enums#cuecopydst) |
| `COPYCUEDSTMODE` | UInt32 |  | [CueCopyDstMode](MA3-Enums#cuecopydstmode) |

## StorePreferencesExec

Container with no properties of its own beyond the common ones.

## StorePreferencesGroup

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MOVEGRIDCURSOR1D` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `MOVEGRIDCURSOR2D3D` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |

## StorePreferencesPreset

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `INPUTFILTER` | Handle |  |  |
| `SPEEDMASTER` | Custom |  |  |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `SYNC` | UInt32 |  | [Yes](MA3-Enums#yes) |
| `MAGIC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEPART` | UInt32 |  | [CuePartMode](MA3-Enums#cuepartmode) |
| `OFFFADE` | Int64Time |  |  |
| `DELAYTOPHASE` | UInt32 |  | [Yes](MA3-Enums#yes) |

## StorePreferencesSequence

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `AUTOSTART` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOFIX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOMP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELEASEFIRSTCUE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SOFTLTP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUECOMMAND` | UInt8 |  | [CueCommandMode](MA3-Enums#cuecommandmode) |
| `XFADEMODE` | UInt32 |  | [XFadeMode](MA3-Enums#xfademode) |
| `XFADERELOAD` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SWAPPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KILLPROTECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEEXECUTORTIME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OFFWHENOVERRIDDEN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FREEZENSHOTATEND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SEQUMIB` | UInt8 |  | [MibEnableMode](MA3-Enums#mibenablemode) |
| `SEQUMIBMODE` | UInt8 |  | [MibModeSequence](MA3-Enums#mibmodesequence) |
| `AUTOPREPOS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `WRAPAROUND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RESTARTMODE` | UInt8 |  | [SeqRestartMode](MA3-Enums#seqrestartmode) |
| `MASTERGOMODE` | UInt8 |  | [SeqMasterGoMode](MA3-Enums#seqmastergomode) |
| `SPEEDFROMRATE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TRACKING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INCLUDELINKLASTGO` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt8 |  | [PlaybackPriority](MA3-Enums#playbackpriority) |
| `PLAYBACKMASTER` | Custom |  |  |
| `RATEMASTER` | Custom |  |  |
| `SPEEDMASTER` | Custom |  |  |
| `RATESCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `SPEEDSCALE` | Int8 |  | [SpeedScale](MA3-Enums#speedscale) |
| `INPUTFILTER` | Handle |  |  |
| `OUTPUTFILTER` | Handle |  |  |
| `PREFERCUEAPPEARANCE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `EXECUTORDISPLAYMODE` | UInt8 |  | [ExecDisplayMode](MA3-Enums#execdisplaymode) |
| `CUEZEROMODE` | UInt8 |  | [CueZeroMode](MA3-Enums#cuezeromode) |
| `CUEFADE` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEDELAY` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEINFADE` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEINDELAY` | Int64Time |  | [TimingMaster](MA3-Enums#timingmaster) |
| `CUEOUTFADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `CUEOUTDELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `SNAPDELAY` | Int64Time |  |  |
| `TRANSITION` | UInt8 |  | [TransitionType](MA3-Enums#transitiontype) |
| `INDIVIDUALTIMING` | UInt32 |  | [IndividualTiming](MA3-Enums#individualtiming) |
| `PRESET1FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET1DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET2FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET2DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET3FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET3DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET4FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET4DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET5FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET5DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET6FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET6DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET7FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET7DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET8FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET8DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET9FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET9DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET10FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET10DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET11FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET11DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET12FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET12DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET13FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET13DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET14FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET14DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET15FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET15DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET16FADE` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `PRESET16DELAY` | Int64Time |  | [TimingMasterWithDefault](MA3-Enums#timingmasterwithdefault) |
| `COMMANDDELAY` | Int64Time |  |  |
| `MIBMODE` | UInt8 |  | [MibMode](MA3-Enums#mibmode) |
| `MIBFADE` | Int64Time |  | [MibTiming](MA3-Enums#mibtiming) |
| `MIBDELAY` | Int64Time |  | [MibTiming](MA3-Enums#mibtiming) |
| `MIBMULTISTEP` | UInt32 |  | [MibMultiStep](MA3-Enums#mibmultistep) |

## StorePreferencesTimecode

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OFFSETTCSLOT` | Int64SignedTime |  |  |
| `LOOPMODE` | UInt8 |  | [LoopMode](MA3-Enums#loopmode) |
| `LOOPCOUNT` | UInt32 |  |  |
| `TCSLOT` | Int8 |  |  |
| `AUTOSTART` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SWITCHOFF` | UInt64 |  | [PlaybacksOff](MA3-Enums#playbacksoff) |
| `GOTO` | UInt64 |  | [RecordGo](MA3-Enums#recordgo) |
| `ASSERTPREVEVENTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKANDRECORD` | UInt64 |  | [EventsPlaybackRecord](MA3-Enums#eventsplaybackrecord) |
| `RECORDTIMEDCUES` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `RECORDCUECOMMANDS` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `RECORDMACROEVENTS` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `RECORDREMOTEEVENTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERBITS` | UInt32 |  |  |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormatDefault](MA3-Enums#frameformatdefault) |

## StorePreferencesTimer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TIMERMODE` | UInt8 |  | [TimerMode](MA3-Enums#timermode) |
| `TIMEREADOUT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `RESTARTOPTION` | UInt8 |  | [RestartOption](MA3-Enums#restartoption) |
| `TIMERLINKTYPE` | UInt32 |  | NoName |
| `TIMERTRIGGERTOKEN` | UInt8 |  | [TimerTriggerToken](MA3-Enums#timertriggertoken) |
| `COUNTDOWNALERTTYPE` | UInt8 |  | [CountdownAlertType](MA3-Enums#countdownalerttype) |
| `COUNTDOWNALERTRANGE` | UInt8 |  | [CountdownAlertRange](MA3-Enums#countdownalertrange) |
| `COUNTDOWNDURATION` | Int64Time |  |  |
| `ALERTCOMMAND` | String |  |  |
| `ALERTTEXT` | String |  |  |
| `FRAMEFORMAT` | UInt8 |  | [FrameFormatDefault](MA3-Enums#frameformatdefault) |
| `ALERTDURATION` | Int64Time |  |  |

## StorePreferencesViews

Container with no properties of its own beyond the common ones. Its children are: [FixtureSheetSettingsCollect](MA3-Properties#fixturesheetsettingscollect), [DmxSheetSettingsCollect](MA3-Properties#dmxsheetsettingscollect), [SequenceSheetSettingsCollect](MA3-Properties#sequencesheetsettingscollect), [ContentSheetSettingsCollect](MA3-Properties#contentsheetsettingscollect), [View3DSettingsCollect](MA3-Properties#view3dsettingscollect), [MessageGridSettingsCollect](MA3-Properties#messagegridsettingscollect), [RunningPlaybacksSettingsCollect](MA3-Properties#runningplaybackssettingscollect), [ClockWindowSettingsCollect](MA3-Properties#clockwindowsettingscollect), [SmartViewSettingsCollect](MA3-Properties#smartviewsettingscollect), [PoolSettingsCollect](MA3-Properties#poolsettingscollect), [PresetPoolSettingsCollect](MA3-Properties#presetpoolsettingscollect), [CommandlineWindowSettingsCollect](MA3-Properties#commandlinewindowsettingscollect), [HelperWindowSettingsCollect](MA3-Properties#helperwindowsettingscollect), [SelectionViewSettingsCollect](MA3-Properties#selectionviewsettingscollect), [SysteminfoWindowSettingsCollect](MA3-Properties#systeminfowindowsettingscollect), [SysmonWindowSettingsCollect](MA3-Properties#sysmonwindowsettingscollect), [WindowSettingsCollect](MA3-Properties#windowsettingscollect), [GelPoolSettingsCollect](MA3-Properties#gelpoolsettingscollect), [TimecodeWindowSettingsCollect](MA3-Properties#timecodewindowsettingscollect), [WindowAgendaSettingsCollect](MA3-Properties#windowagendasettingscollect), [WindowPhaserEditorSettingsCollect](MA3-Properties#windowphasereditorsettingscollect), [ColorPickerSettingsCollect](MA3-Properties#colorpickersettingscollect), [RdmWindowSettingsCollect](MA3-Properties#rdmwindowsettingscollect), [SpecialWindowSettingsCollect](MA3-Properties#specialwindowsettingscollect), [EncoderBarWindowSettingsCollect](MA3-Properties#encoderbarwindowsettingscollect), [LayoutViewSettingsCollect](MA3-Properties#layoutviewsettingscollect), [WindowInfoSettingsCollect](MA3-Properties#windowinfosettingscollect), [PlaybackWindowSettingsCollect](MA3-Properties#playbackwindowsettingscollect), [BitmapPoolSettingsCollect](MA3-Properties#bitmappoolsettingscollect), [ExecConfigPoolSettingsCollect](MA3-Properties#execconfigpoolsettingscollect), [FilterPoolSettingsCollect](MA3-Properties#filterpoolsettingscollect), [GeneratorPoolSettingsCollect](MA3-Properties#generatorpoolsettingscollect), [GroupPoolSettingsCollect](MA3-Properties#grouppoolsettingscollect), [LayoutPoolSettingsCollect](MA3-Properties#layoutpoolsettingscollect), [MacroPoolSettingsCollect](MA3-Properties#macropoolsettingscollect), [MatricksPoolSettingsCollect](MA3-Properties#matrickspoolsettingscollect), [PagePoolSettingsCollect](MA3-Properties#pagepoolsettingscollect), [PluginPoolSettingsCollect](MA3-Properties#pluginpoolsettingscollect), [QuickeyPoolSettingsCollect](MA3-Properties#quickeypoolsettingscollect), [SequencePoolSettingsCollect](MA3-Properties#sequencepoolsettingscollect), [TimecodePoolSettingsCollect](MA3-Properties#timecodepoolsettingscollect), [TimerPoolSettingsCollect](MA3-Properties#timerpoolsettingscollect), [WorldPoolSettingsCollect](MA3-Properties#worldpoolsettingscollect), [PresetDynamicPoolSettingsCollect](MA3-Properties#presetdynamicpoolsettingscollect), [PresetAllPoolSettingsCollect](MA3-Properties#presetallpoolsettingscollect), [PresetDimmerPoolSettingsCollect](MA3-Properties#presetdimmerpoolsettingscollect), [PresetPositionPoolSettingsCollect](MA3-Properties#presetpositionpoolsettingscollect), [PresetGoboPoolSettingsCollect](MA3-Properties#presetgobopoolsettingscollect), [PresetColorPoolSettingsCollect](MA3-Properties#presetcolorpoolsettingscollect), [PresetBeamPoolSettingsCollect](MA3-Properties#presetbeampoolsettingscollect), [PresetFocusPoolSettingsCollect](MA3-Properties#presetfocuspoolsettingscollect), [PresetControlPoolSettingsCollect](MA3-Properties#presetcontrolpoolsettingscollect), [PresetShapersPoolSettingsCollect](MA3-Properties#presetshaperspoolsettingscollect), [PresetVideoPoolSettingsCollect](MA3-Properties#presetvideopoolsettingscollect), [SoundPoolSettingsCollect](MA3-Properties#soundpoolsettingscollect), [TimecodeSlotPoolSettingsCollect](MA3-Properties#timecodeslotpoolsettingscollect), [VideoPoolSettingsCollect](MA3-Properties#videopoolsettingscollect), [ShapePoolSettingsCollect](MA3-Properties#shapepoolsettingscollect), [MasterWindowSettingsCollect](MA3-Properties#masterwindowsettingscollect).

## SubfixtureOverview

Container with no properties of its own beyond the common ones. Its children are: [FTSubfixture](MA3-Properties#ftsubfixture).

## SwipeButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `SELECTIONCHANGED` | Signal |  |  |
| `DIRECTCOMMAND` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTQUOTATION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTWITHCOMMANDLINE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEMPTYSELECTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPREFIX` | String |  |  |
| `INTERNALROLE` | UInt8 |  | [Roles](MA3-Enums#roles) |
| `SELECTEDITEMIDX` | UInt32 | yes |  |
| `SELECTEDITEMVALUEI64` | Int64 | yes |  |
| `SELECTEDITEMVALUESTR` | String | yes |  |

## SwipeButtonList

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `SELECTIONCHANGED` | Signal |  |  |
| `DIRECTCOMMAND` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTQUOTATION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTWITHCOMMANDLINE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEMPTYSELECTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPREFIX` | String |  |  |
| `INTERNALROLE` | UInt8 |  | [Roles](MA3-Enums#roles) |
| `SELECTEDITEMIDX` | UInt32 | yes |  |
| `SELECTEDITEMVALUEI64` | Int64 | yes |  |
| `SELECTEDITEMVALUESTR` | String | yes |  |
| `OPTIONHEIGHT` | Int16 |  |  |
| `SELECTEDOPTIONTEXTCOLOR` | Handle |  |  |
| `SELECTEDOPTIONBACKCOLOR` | Handle |  |  |
| `OPTIONAREAMARGIN` | 4Ints |  |  |

## SymbolImage

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `FILENAME` | String |  |  |
| `FILEPATH` | String |  |  |
| `FILESIZE` | UInt32 | yes |  |
| `FILECONTENT` | String |  |  |
| `SOURCE` | UInt8 | yes | [CachedObjectSource](MA3-Enums#cachedobjectsource) |
| `INSTALLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISRESOURCE` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `INSTREAM` | UInt32 | yes | [YesNo](MA3-Enums#yesno) |
| `WIDTH` | Int16 | yes |  |
| `HEIGHT` | Int16 | yes |  |
| `ADDALPHA` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `COLORKEYLIGHTFROM` | Custom |  |  |
| `COLORKEYLIGHTTO` | Custom |  |  |
| `COLORKEYSELECTIONFROM` | Custom |  |  |
| `COLORKEYSELECTIONTO` | Custom |  |  |

## Symbols

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## SysmonWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |

## SysmonWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## SysteminfoWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `DISPVIEW` | UInt8 |  | [DispView](MA3-Enums#dispview) |

## SysteminfoWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## TabRegistry

Container with no properties of its own beyond the common ones.

## Tag

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `TAGTYPE` | UInt8 |  | [TagType](MA3-Enums#tagtype) |
| `FORWARDCOMMANDS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DUMMYASSIGNABLE` | UInt8 | yes |  |
| `ACTION` | Custom |  | [TagActionToken](MA3-Enums#tagactiontoken) |

## TagFakeCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TARGET` | Handle | yes |  |

## TagReference

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DATAPOOL` | Handle | yes |  |
| `CLASS` | String | yes |  |
| `OBJECTHANDLE` | Handle | yes |  |
| `PROTECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |

## Tags

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## TCSlot

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `APPEARANCE` | Handle |  |  |
| `COLOR` | Custom |  |  |
| `IMAGE` | Handle |  |  |
| `IMAGEMODE` | UInt8 |  | [ImageBackGroundMode](MA3-Enums#imagebackgroundmode) |
| `IMAGER` | UInt8 |  |  |
| `IMAGEG` | UInt8 |  |  |
| `IMAGEB` | UInt8 |  |  |
| `IMAGEALPHA` | UInt8 |  |  |
| `IMAGERGBA` | String |  |  |
| `BACKR` | UInt8 |  |  |
| `BACKG` | UInt8 |  |  |
| `BACKB` | UInt8 |  |  |
| `BACKALPHA` | UInt8 |  |  |
| `BACKRGBA` | String |  |  |
| `MEDIAFILENAME` | String |  |  |
| `IMAGEROTATION` | UInt8 |  | [ImageRotation](MA3-Enums#imagerotation) |
| `IMAGEMIRROR` | UInt8 |  | [ImageMirror](MA3-Enums#imagemirror) |
| `CREATEDBY` | UInt8 |  | [CreateBy](MA3-Enums#createby) |
| `IPX` | Int16 |  |  |
| `IPY` | Int16 |  |  |
| `IPW` | Int16 |  |  |
| `IPH` | Int16 |  |  |
| `PREROLL` | Int64Time |  |  |
| `AFTERROLL` | Int64Time |  |  |
| `GENERATORSTARTTIME` | Int64Time |  |  |
| `GENERATORENDTIME` | Int64Time |  | [GeneratorLimits](MA3-Enums#generatorlimits) |
| `GENERATORLOOPED` | UInt8 |  | [Yes](MA3-Enums#yes) |
| `GENERATORFRAMEUNIT` | UInt8 |  | [FrameFormat](MA3-Enums#frameformat) |
| `AFTERROLLCOLOR` | RGBA8 |  |  |
| `OFFCOLOR` | RGBA8 |  |  |
| `EXTERNALSOURCECOLOR` | RGBA8 |  |  |
| `GENERATORCOLOR` | RGBA8 |  |  |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `USERBITS` | UInt32 |  |  |
| `RESTARTOPTION` | UInt8 |  | [RestartOption](MA3-Enums#restartoption) |
| `SOURCEIP` | Custom | yes |  |
| `TIMESTRING` | String | yes |  |
| `TIME` | Int64 | yes |  |

## Temp

Container with no properties of its own beyond the common ones. Its children are: [Cmdlines](MA3-Properties#cmdlines), [LogInterface](MA3-Properties#loginterface), [TestRGBInterface](MA3-Properties#testrgbinterface), [ScribbleEdit](MA3-Properties#scribbleedit), [LoadedPlaybacks](MA3-Properties#loadedplaybacks), [DriveCollect](MA3-Properties#drivecollect), [PultCollect](MA3-Properties#pultcollect), [Camera](MA3-Properties#camera), [ReleaseFile](MA3-Properties#releasefile), [SoundChannels](MA3-Properties#soundchannels), [ProgLayers](MA3-Properties#proglayers), [TempNetworkInterfaces](MA3-Properties#tempnetworkinterfaces), [LayoutCameraObject](MA3-Properties#layoutcameraobject), [Timezones](MA3-Properties#timezones), [MidiInDescriptions](MA3-Properties#midiindescriptions), [MidiOutDescriptions](MA3-Properties#midioutdescriptions), [AudioInDescriptions](MA3-Properties#audioindescriptions), [RenderQuality](MA3-Properties#renderquality), [MultiPatchBase](MA3-Properties#multipatchbase), [ColorTheme](MA3-Properties#colortheme), [TempMVRExchange](MA3-Properties#tempmvrexchange), [ConvertTask](MA3-Properties#converttask), [NtpMonitor](MA3-Properties#ntpmonitor), [MidiMonitor](MA3-Properties#midimonitor), [Filter](MA3-Properties#filter), [PhaserStepsPredefinedCurves](MA3-Properties#phaserstepspredefinedcurves).

## TempMVRExchange

Container with no properties of its own beyond the common ones. Its children are: [MVRServiceCollect](MA3-Properties#mvrservicecollect), [MVRFileCollect](MA3-Properties#mvrfilecollect).

## TempNetworkInterfaces

Container with no properties of its own beyond the common ones. Its children are: [TempNetworkRemoteInterfaceCollect](MA3-Properties#tempnetworkremoteinterfacecollect).

## TempNetworkRemoteInterfaceCollect

Container with no properties of its own beyond the common ones.

## TemporaryWindowSettings

Container with no properties of its own beyond the common ones. Its children are: [SequenceSheetSettings](MA3-Properties#sequencesheetsettings), [TimecodeWindowSettings](MA3-Properties#timecodewindowsettings), [PatchEditorSettings](MA3-Properties#patcheditorsettings), [PatchLiveSettings](MA3-Properties#patchlivesettings), [MatricksWindowSettings](MA3-Properties#matrickswindowsettings), [PresetEditorSettings](MA3-Properties#preseteditorsettings), [WindowPhaserEditorSettings](MA3-Properties#windowphasereditorsettings), [FixtureEditorSettings](MA3-Properties#fixtureeditorsettings), [ExecEditorSettings](MA3-Properties#execeditorsettings), [View3DSettings](MA3-Properties#view3dsettings), [RenderQuality](MA3-Properties#renderquality), [WindowInfoSettings](MA3-Properties#windowinfosettings), [SelectionViewSettings](MA3-Properties#selectionviewsettings), [CloningWindowSettings](MA3-Properties#cloningwindowsettings), [SequencePoolSettings](MA3-Properties#sequencepoolsettings), [GroupPoolSettings](MA3-Properties#grouppoolsettings), [PresetPoolSettings](MA3-Properties#presetpoolsettings), [PagePoolSettings](MA3-Properties#pagepoolsettings), [MacroPoolSettings](MA3-Properties#macropoolsettings), [PoolSettings](MA3-Properties#poolsettings), [RunningPlaybacksSettings](MA3-Properties#runningplaybackssettings), [MessageCenterSettings](MA3-Properties#messagecentersettings), [RecipeSheetSettings](MA3-Properties#recipesheetsettings), [ShapeSheetSettings](MA3-Properties#shapesheetsettings), [FixtureTypeEditorSettings](MA3-Properties#fixturetypeeditorsettings), [DmxModeEditorSettings](MA3-Properties#dmxmodeeditorsettings), [MasterWindowSettings](MA3-Properties#masterwindowsettings), [DMXSheetSettings](MA3-Properties#dmxsheetsettings), [AtFilterSettings](MA3-Properties#atfiltersettings).

## TempStoreSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `NEWNAME` | String |  |  |
| `SCREENCONTENTMASK` | UInt32 |  |  |
| `SCREENCONTENTDISPLAY1` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY2` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY3` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY4` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY5` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY6` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY7` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `IMAGESTORESOURCE` | UInt32 |  | [ImageStoreSource](MA3-Enums#imagestoresource) |
| `IMAGEDISPLAYINDEX` | UInt32 |  | [StoreDisplayNumber](MA3-Enums#storedisplaynumber) |
| `IMAGENDIINDEX` | UInt32 |  |  |
| `IMAGENDISOURCE` | Handle |  |  |
| `IMAGERESOLUTION` | Int32 |  | [ImageResolution](MA3-Enums#imageresolution) |
| `CHANNELFILTER` | UInt8 |  | [ChannelFilterMode](MA3-Enums#channelfiltermode) |
| `STORELOOK` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STORESCREENSHOT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STOREMODE` | Int8 |  | [StoremodeRadio](MA3-Enums#storemoderadio) |
| `STORESOURCE` | UInt8 |  | [StoreSource](MA3-Enums#storesource) |
| `STOREEMBEDDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STOREMATRICKS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESETINPUTFILTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `UPDATEINPUTFILTER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `KEEPACTIVATION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CUEONLY` | UInt32 |  | [CopyCueOnly](MA3-Enums#copycueonly) |
| `PRESETMODE` | UInt8 |  | [PresetModeDefault](MA3-Enums#presetmodedefault) |
| `UPDATEPRESETMODE` | UInt8 |  | [PresetModeDefault](MA3-Enums#presetmodedefault) |
| `UPDATEMODEPRESETS` | UInt8 |  | [Update](MA3-Enums#update) |
| `UPDATEMODECUES` | UInt8 |  | [Update](MA3-Enums#update) |
| `GRIDMERGEMODE` | UInt32 |  | [GridMergeMode](MA3-Enums#gridmergemode) |
| `COPYMODE` | Int8 |  | [StoremodeRadio](MA3-Enums#storemoderadio) |
| `COPYCUEONLY` | UInt32 |  | [CopyCueOnly](MA3-Enums#copycueonly) |
| `UPDATECUEONLY` | UInt32 |  | [CueOnly](MA3-Enums#cueonly) |
| `RECIPESTOREMODE` | UInt32 |  | [RecipeStoreMode](MA3-Enums#recipestoremode) |
| `COPYCUESRC` | UInt32 |  | [CueCopySrc](MA3-Enums#cuecopysrc) |
| `COPYCUEDST` | UInt32 |  | [CueCopyDst](MA3-Enums#cuecopydst) |
| `COPYCUEDSTMODE` | UInt32 |  | [CueCopyDstMode](MA3-Enums#cuecopydstmode) |
| `COPYTRACKINGSHIELD` | UInt32 |  | [TrackingShield](MA3-Enums#trackingshield) |
| `TRACKINGSHIELD` | UInt32 |  | [TrackingShield](MA3-Enums#trackingshield) |
| `UITRACKINGSHIELD` | UInt32 |  | [TrackingShieldPopup](MA3-Enums#trackingshieldpopup) |
| `UIUPDATETRACKINGSHIELD` | UInt32 |  | [TrackingShieldPopup](MA3-Enums#trackingshieldpopup) |
| `CUEOPERATIONMODE` | Int32 |  | [CueOperationMode](MA3-Enums#cueoperationmode) |
| `DIMMERCUEONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UPDATECUEOPERATIONMODE` | Int32 |  | [CueOperationMode](MA3-Enums#cueoperationmode) |
| `UPDATEDIMMERCUEONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## TestRGBInterface

Container with no properties of its own beyond the common ones.

## Texture

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `FILENAME` | String |  |  |
| `TEXTURERECT` | Custom | yes |  |
| `TEXTUREINDEX` | Int16 | yes |  |

## TextureCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `WIDTH` | UInt16 |  |  |
| `HEIGHT` | UInt16 |  |  |
| `DEPTH` | Int32 |  |  |

## Textures

Container with no properties of its own beyond the common ones. Its children are: [Texture](MA3-Properties#texture), [SecureTexture](MA3-Properties#securetexture), [Backdrop](MA3-Properties#backdrop).

## Timecode

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `CURSOR` | Int64SignedTime |  |  |
| `DURATION` | Int64SignedTime |  |  |
| `OFFSETTCSLOT` | Int64SignedTime |  |  |
| `RAWOFFSETTCSLOT` | Int64 |  |  |
| `RAWDURATION` | Int64 |  |  |
| `LOOPMODE` | UInt8 |  | [LoopMode](MA3-Enums#loopmode) |
| `LOOPCOUNT` | UInt32 |  |  |
| `TIMEMARKERS` | Handle | yes |  |
| `TCSLOT` | Int8 |  |  |
| `AUTOSTART` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSTOP` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SWITCHOFF` | UInt64 |  | [PlaybacksOff](MA3-Enums#playbacksoff) |
| `GOTO` | UInt64 |  | [RecordGo](MA3-Enums#recordgo) |
| `ASSERTPREVEVENTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKANDRECORD` | UInt64 |  | [EventsPlaybackRecord](MA3-Enums#eventsplaybackrecord) |
| `RECORDTIMEDCUES` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `RECORDCUECOMMANDS` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `RECORDMACROEVENTS` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `RECORDREMOTEEVENTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERBITS` | UInt32 |  |  |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormatDefault](MA3-Enums#frameformatdefault) |
| `RESTARTOPTION` | UInt8 |  | [RestartOption](MA3-Enums#restartoption) |
| `TYPE` | String | yes |  |
| `USER` | String | yes |  |
| `LOADFROMDEFAULT` | Method |  |  |
| `SAVETODEFAULT` | Method |  |  |
| `STARTRECORDING` | Method |  |  |
| `STOPRECORDING` | Method |  |  |
| `ISRECORDING` | Method |  |  |

## TimecodeGridColumnConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTCOLUMNS` | Custom |  |  |
| `ALLOWADDCONTENT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWADDNEWLINE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWMERGECHILDREN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `USERCHANGEDSORTING` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSINVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `INITIALWHITEFILTER` | UInt32 |  |  |
| `MOVECOLUMNS` | Method |  |  |

## TimecodeGridColumnFilter

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `INCLUSIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `BITS` | Custom |  |  |

## TimecodePoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [TimecodePoolAction](MA3-Enums#timecodepoolaction) |

## TimecodePoolSettingsCollect

Container with no properties of its own beyond the common ones.

## TimecodeRecStatusIcon

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `CATEGORY` | UInt16 |  | [GE_StatusCategory](MA3-Enums#ge-statuscategory) |
| `ACTIVEICON` | Texture |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `INACTIVEICONCOLOR` | Handle |  |  |
| `BLINKENABLED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LOCALONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |

## Timecodes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## TimecodeSlotPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [TimecodeSlotPoolAction](MA3-Enums#timecodeslotpoolaction) |

## TimecodeSlotPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## TimecodeSlots

Container with no properties of its own beyond the common ones. Its children are: [TCSlot](MA3-Properties#tcslot).

## TimecodeStatuses

Container with no properties of its own beyond the common ones.

## TimecodeWindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `TIMECODE` | Handle |  |  |
| `TIMECODEHANDLE` | Handle |  |  |
| `TOOL` | UInt8 |  | [TimecodeTool](MA3-Enums#timecodetool) |
| `CURSORSCROLLMODE` | UInt8 |  | [TimeCursorScrollMode](MA3-Enums#timecursorscrollmode) |
| `VIEWMODE` | UInt8 |  | [TCViewMode](MA3-Enums#tcviewmode) |
| `TEXTMODE` | UInt8 |  | [TCTextMode](MA3-Enums#tctextmode) |
| `TIMELINEONLY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CURRENTTIMECODE` | Handle | yes |  |
| `SHOWTIMELINE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWTIME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWTIMECURSOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `PLAYBACKTOOLBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `EVENTDIAMOND` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `EVENTSYMBOL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `EVENTCUENUMBER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `EVENTCUENAME` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `EVENTCMDINDICATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MARKERINTRACKS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONCOUNT` | String | yes |  |
| `TIMEDISPLAYFORMAT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormatDefault](MA3-Enums#frameformatdefault) |

## TimecodeWindowSettingsCollect

Container with no properties of its own beyond the common ones.

## TimecodeWindowSharedContainer

Container with no properties of its own beyond the common ones. Its children are: [TimecodeWindowSharedData](MA3-Properties#timecodewindowshareddata).

## TimecodeWindowSharedData

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SELECTIONTARGETTYPE` | UInt8 |  | [TimecodeSelectionTarget](MA3-Enums#timecodeselectiontarget) |
| `SETUP` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `LASTEVENT` | UInt64 |  | [TimecodeSelectLastEventMode](MA3-Enums#timecodeselectlasteventmode) |
| `GETSELECTION` | Method |  |  |

## TimeConfig

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DAYLIGHTSAVINGSTATE` | Int32 | yes |  |
| `HOUR` | Int8 |  |  |
| `MINUTE` | Int8 |  |  |
| `SECOND` | Int8 |  |  |
| `DAY` | Int8 |  |  |
| `MONTH` | Int8 |  | [Month](MA3-Enums#month) |
| `YEAR` | UInt16 |  |  |
| `TIMEZONE` | Float |  |  |
| `TIMEZONESTR` | String |  |  |
| `LONGITUDE` | Float |  |  |
| `LATITUDE` | Float |  |  |
| `LOCALTIME` | Custom | yes |  |
| `LOCALTIMEMS` | UInt64 |  |  |
| `ONPCSYSTEMTIMEOFFSET` | Int64 |  |  |
| `YESTERDAYDAWN` | Custom | yes |  |
| `YESTERDAYSUNRISE` | Custom | yes |  |
| `YESTERDAYSUNSET` | Custom | yes |  |
| `YESTERDAYDUSK` | Custom | yes |  |
| `TODAYDAWN` | Custom | yes |  |
| `TODAYSUNRISE` | Custom | yes |  |
| `TODAYSUNSET` | Custom | yes |  |
| `TODAYDUSK` | Custom | yes |  |
| `TOMORROWDAWN` | Custom | yes |  |
| `TOMORROWSUNRISE` | Custom | yes |  |
| `TOMORROWSUNSET` | Custom | yes |  |
| `TOMORROWDUSK` | Custom | yes |  |
| `DAYLIGHTDAYSTART` | UInt8 |  |  |
| `DAYLIGHTMONTHSTART` | UInt8 |  | [Month](MA3-Enums#month) |
| `DAYLIGHTDAYEND` | UInt8 |  |  |
| `DAYLIGHTMONTHEND` | UInt8 |  | [Month](MA3-Enums#month) |
| `DAYLIGHTSAVINGENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOTIMEZONE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TIMEOFFORWARDTIMESHIFT` | Int64Time |  |  |
| `TIMEOFBACKWARDTIMESHIFT` | Int64Time |  |  |
| `NTPTIMESERVERIP` | Custom |  |  |
| `NTPTIMESERVERNAME` | String |  |  |
| `TIMESYNCMODE` | UInt32 |  | [ExternTimeSyncMode](MA3-Enums#externtimesyncmode) |
| `SETCLOCK` | Method |  |  |

## TimeLogBuffer

Container with no properties of its own beyond the common ones.

## Timer

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `TIMERMODE` | UInt8 |  | [TimerMode](MA3-Enums#timermode) |
| `TIMEREADOUT` | UInt8 |  | [TimeDisplayFormatDefault](MA3-Enums#timedisplayformatdefault) |
| `RESTARTOPTION` | UInt8 |  | [RestartOption](MA3-Enums#restartoption) |
| `TIMERLINKTYPE` | UInt32 |  | NoName |
| `TIMEREXECLINKUSERPROFILE` | String |  |  |
| `TIMERTRIGGERTOKEN` | UInt8 |  | [TimerTriggerToken](MA3-Enums#timertriggertoken) |
| `COUNTDOWNALERTTYPE` | UInt8 |  | [CountdownAlertType](MA3-Enums#countdownalerttype) |
| `COUNTDOWNALERTRANGE` | UInt8 |  | [CountdownAlertRange](MA3-Enums#countdownalertrange) |
| `COUNTDOWNDURATION` | Int64Time |  |  |
| `ELAPSEDTIME` | Int64Time | yes |  |
| `REMAININGTIME` | Int64Time | yes |  |
| `ALERTCOMMAND` | String |  |  |
| `ALERTTEXT` | String |  |  |
| `FRAMEFORMAT` | UInt8 |  | [FrameFormat](MA3-Enums#frameformat) |
| `ALERTDURATION` | Int64Time |  |  |
| `LOADFROMDEFAULT` | Method |  |  |
| `SAVETODEFAULT` | Method |  |  |
| `STOPWATCHCOLOR` | RGBA8 |  |  |
| `COUNTDOWNCOLOR` | RGBA8 |  |  |
| `CONFIRMEDCOLOR` | RGBA8 |  |  |
| `TYPE` | String | yes |  |
| `USER` | String | yes |  |
| `TRIGGER` | String | yes |  |

## TimerPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TIMERACTION` | UInt8 |  | [TimerAction](MA3-Enums#timeraction) |

## TimerPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Timers

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## Timezone

Container with no properties of its own beyond the common ones.

## Timezones

Container with no properties of its own beyond the common ones. Its children are: [Timezone](MA3-Properties#timezone).

## Touch

Container with no properties of its own beyond the common ones.

## TouchDevices

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SAVEDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYREMOTE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FILTERRULES` | Custom | yes |  |

## Track

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `TARGET` | Handle |  |  |
| `PLAY` | UInt64 |  | [ECPlay](MA3-Enums#ecplay) |
| `REC` | UInt64 |  | [ECRec](MA3-Enums#ecrec) |

## TrackGroup

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `PLAY` | UInt64 |  | [ECPlay](MA3-Enums#ecplay) |
| `REC` | UInt64 |  | [ECRec](MA3-Enums#ecrec) |

## TrackSheetGridColumnConfiguration

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTCOLUMNS` | Custom |  |  |
| `ALLOWADDCONTENT` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWADDNEWLINE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWMERGECHILDREN` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `USERCHANGEDSORTING` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `ALLCOLUMNSINVISIBLE` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `INITIALWHITEFILTER` | UInt32 |  |  |
| `MOVECOLUMNS` | Method |  |  |

## UIChannel

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `TYPE` | String | yes |  |
| `SUBATTRIBUTE` | String | yes |  |
| `SNAP` | UInt32 | yes | [Yes](MA3-Enums#yes) |
| `MASTER` | UInt32 | yes | [MasterReaction](MA3-Enums#masterreaction) |

## UIChannels

Container with no properties of its own beyond the common ones. Its children are: [UIChannel](MA3-Properties#uichannel).

## UIGridBoundUIControls

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |

## UIGridButtonsCollect

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |

## UIGridFilterBlock

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |

## UIGridInternals

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |

## UILayoutGrid

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |

## UIObject

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |

## UiScreen

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `DELIMITERTEXTURE` | Texture |  |  |
| `DELIMITERCOLOR` | Handle |  |  |
| `ACTIVEDELIMITERCOLOR` | Handle |  |  |
| `DELIMITERSIZE` | Int16 |  |  |
| `SELECTIONFRAME` | Texture |  |  |
| `BLOCKERTEXTURE` | Texture |  |  |
| `BLOCKERCOLOR` | Handle |  |  |
| `WINDOWRECT` | Custom |  |  |
| `VIEWW` | Int16 |  | [RequestedSize](MA3-Enums#requestedsize) |
| `VIEWH` | Int16 |  | [RequestedSize](MA3-Enums#requestedsize) |

## Undo

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `UINDEX` | UInt8 | yes |  |
| `ELAPSEDTIME` | Int64Time | yes |  |
| `SESSIONTIME` | Custom | yes |  |

## Undos

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `UNDOINDEX` | UInt32 |  |  |

## Unknown

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SAVEDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYDEVICES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFYREMOTE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `FILTERRULES` | Custom | yes |  |

## USBDeviceHID

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CONNECTED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `CONNECTEDCOUNT` | UInt32 | yes |  |
| `IP` | Custom | yes |  |

## UsbDeviceMouse

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CONNECTED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `CONNECTEDCOUNT` | UInt32 | yes |  |
| `IP` | Custom | yes |  |
| `DEVNODE` | String | yes |  |
| `USBADDR` | String | yes |  |

## USBDeviceStorage

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CONNECTED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `CONNECTEDCOUNT` | UInt32 | yes |  |
| `IP` | Custom | yes |  |
| `MOUNTPOINT` | String | yes |  |

## USBDeviceUnknown

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CONNECTED` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `CONNECTEDCOUNT` | UInt32 | yes |  |
| `IP` | Custom | yes |  |
| `DEVICETYPEID` | String | yes |  |
| `DEVICEKEY` | String | yes |  |

## UsbNotifier

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `MOTORPREDICTP` | Double |  |  |
| `MOTORPREDICTI` | Double |  |  |
| `MOTORPREDICTD` | Double |  |  |

## User

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PASSWORD` | Custom |  |  |
| `PROFILE` | Handle |  |  |
| `SCREENCONFIG` | Handle |  |  |
| `RIGHTS` | UInt8 |  | [UserRightsWithoutNone](MA3-Enums#userrightswithoutnone) |
| `LANGUAGE` | String |  |  |
| `KEYBOARD` | Handle |  |  |
| `PRIVACYPOLICY` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WEBREMOTELOGIN` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |

## UserAttribute

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `NATURALREADOUT` | Int8 |  | [ValueReadoutModeDefault](MA3-Enums#valuereadoutmodedefault) |
| `ENCODERRESOLUTION` | Int32 |  | [AttriebuteEncoderResolutionDefault](MA3-Enums#attriebuteencoderresolutiondefault) |
| `ENCODERPRESSFACTOR` | Int32 |  | [EncoderFactor](MA3-Enums#encoderfactor) |
| `IGNORECHANNELFUNCTIONS` | UInt32 |  | [Yes](MA3-Enums#yes) |

## UserAttributePreferences

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DUALENCODERFACTOR` | Int32 |  | [EncoderFactor](MA3-Enums#encoderfactor) |
| `DUALENCODERPRESSFACTOR` | Int32 |  | [EncoderFactor](MA3-Enums#encoderfactor) |
| `TIMELAYERRESOLUTION` | Int32 |  | [AttriebuteEncoderResolutionSmall](MA3-Enums#attriebuteencoderresolutionsmall) |
| `PHASERLAYERRESOLUTION` | Int32 |  | [AttriebuteEncoderResolutionSmall](MA3-Enums#attriebuteencoderresolutionsmall) |
| `LINKRESOLUTION` | UInt8 |  | [EncoderLinkResolution](MA3-Enums#encoderlinkresolution) |

## UserEncoderPageSelector

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `SELECTIONCHANGED` | Signal |  |  |
| `DIRECTCOMMAND` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTQUOTATION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTWITHCOMMANDLINE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLOWEMPTYSELECTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPREFIX` | String |  |  |
| `INTERNALROLE` | UInt8 |  | [Roles](MA3-Enums#roles) |
| `SELECTEDITEMIDX` | UInt32 | yes |  |
| `SELECTEDITEMVALUEI64` | Int64 | yes |  |
| `SELECTEDITEMVALUESTR` | String | yes |  |

## UserEnvironment

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ACTIVESEL` | UInt8 |  | [SelectedSelection](MA3-Enums#selectedselection) |
| `ACTIVESELINDEX` | UInt8 |  |  |
| `FIRSTSTEP` | UInt8 |  |  |
| `LASTSTEP` | UInt8 |  |  |
| `MULTISTEPSELECTED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALLSTEPSELECTED` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNMODE` | UInt8 |  | [AlignMode](MA3-Enums#alignmode) |
| `ALIGNTRANSITION` | UInt8 |  | [TransitionMode](MA3-Enums#transitionmode) |
| `ALIGNROTYZ` | UInt8 |  |  |
| `ALIGNROTXZ` | UInt8 |  |  |
| `ALIGNROTXY` | UInt8 |  |  |
| `ALIGNCOMBINED` | String |  | [AlignMode](MA3-Enums#alignmode) |
| `STEPMASK` | Custom |  | [YesNo](MA3-Enums#yesno) |
| `STEPMASKFIRST` | UInt8 |  |  |
| `STEPMASKLAST` | UInt8 |  |  |
| `PROGPART` | Handle |  |  |
| `SYNC` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SINGLESTEP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FREEZE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CURRENTSELECTIONREF` | Handle | yes |  |

## UserPlugin

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `AUTHOR` | String |  |  |
| `VERSION` | Custom |  |  |
| `PATH` | String |  |  |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `DESTROYONLYONUSERINTERACTION` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## UserProfile

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `DMXREADOUT` | UInt8 |  | [DMXReadoutMode](MA3-Enums#dmxreadoutmode) |
| `NORMALVALUE` | UInt32 |  |  |
| `WHEELRESOLUTION` | UInt8 |  | [DimmerWheelResolution](MA3-Enums#dimmerwheelresolution) |
| `WHEELMODE` | UInt8 |  | [WheelMode](MA3-Enums#wheelmode) |
| `VKEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTINPUTAUXEDITOR` | UInt8 |  | [TextInputEditor](MA3-Enums#textinputeditor) |
| `TEXTINPUTSMALLSCREENTAB` | UInt8 |  | [TextInputEditor](MA3-Enums#textinputeditor) |
| `SCRIBBLECOLOR` | RGBA8 |  |  |
| `SCRIBBLEWIDTHSCALE` | Int32 |  |  |
| `DEFAULTTOKEN` | UInt8 |  |  |
| `ENCODERLINKVALUES` | UInt8 |  | [EncoderLinkValues](MA3-Enums#encoderlinkvalues) |
| `ENCODERLINKTIMING` | UInt8 |  | [EncoderLink](MA3-Enums#encoderlink) |
| `ENCODERLINKPHASER` | UInt8 |  | [EncoderLinkPhaser](MA3-Enums#encoderlinkphaser) |
| `KNOBUISTYLE` | UInt8 |  | [EncoderUIStyle](MA3-Enums#encoderuistyle) |
| `ENCODERUISTYLE` | UInt8 |  | [EncoderUIStyle](MA3-Enums#encoderuistyle) |
| `ACTIVEONLY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MULTISTEPONLY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRECISEEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENENCODER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TIMEKEYTARGET` | UInt32 |  | [TimeKeyTarget](MA3-Enums#timekeytarget) |
| `SHOWUSERENCODER` | UInt8 |  | [ShowUserEncoder](MA3-Enums#showuserencoder) |
| `TCSLOT` | UInt8 |  | [TimecodeSlotShort](MA3-Enums#timecodeslotshort) |
| `VALUEREADOUT` | Int8 |  | [ValueReadoutModeNatural](MA3-Enums#valuereadoutmodenatural) |
| `SPEEDREADOUT` | Int8 |  | [SpeedReadoutMode](MA3-Enums#speedreadoutmode) |
| `PRESETREADOUT` | Int8 |  | [PresetReadoutMode](MA3-Enums#presetreadoutmode) |
| `LAYER` | Int8 |  | [ProgLayer](MA3-Enums#proglayer) |
| `PROGRAMMINGLAYER` | Int8 |  | [ProgrammingLayer](MA3-Enums#programminglayer) |
| `LASTVALUELAYER` | Int8 | yes | [ProgrammingLayer](MA3-Enums#programminglayer) |
| `LASTPHASERLAYER` | Int8 | yes | [ProgrammingLayer](MA3-Enums#programminglayer) |
| `LASTSTEPLAYER` | Int8 | yes | [ProgrammingLayer](MA3-Enums#programminglayer) |
| `PROGRAMMINGLAYERGROUP` | Int8 |  | [ProgrammingLayerGroup](MA3-Enums#programminglayergroup) |
| `HELPPOPUPZOOMFACTOR` | Int32 |  | [ZoomFactor](MA3-Enums#zoomfactor) |
| `OVERLAYFADE` | UInt16 |  |  |
| `TIMEREADOUT` | UInt8 |  | [TimeDisplayFormat](MA3-Enums#timedisplayformat) |
| `FRAMEREADOUT` | UInt8 |  | [FrameFormat](MA3-Enums#frameformat) |
| `COLORREADOUT` | Int8 |  | [ColorDisplayMode](MA3-Enums#colordisplaymode) |
| `OOPSVIEWS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OOPSPROGRAMMER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OOPSSELECTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CREATEOOPS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OOPSCONFIRMATION` | UInt8 |  | [OopsConfirmation](MA3-Enums#oopsconfirmation) |
| `MIRRORSPECIALEXECUTORPAGES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWAPPEARANCEINCUEINPUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSETTINGSINEDITORS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USERS` | Custom | yes |  |
| `CMDLINES` | Custom | yes |  |
| `LASTOPENREMOTESTAB` | UInt8 |  |  |
| `LASTOPENDMXPROTOCOLSTAB` | UInt8 |  |  |
| `PROGUPDATECUEFILTER` | UInt8 |  | [ProgUpdateCueMode](MA3-Enums#progupdatecuemode) |
| `SINGLEDIGITINPUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RESOLVEEXECUTORASSIGNMENTS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PREVIEWVARIABLES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CREATECOMMANDHANDLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTGROUPMASTERMODE` | UInt8 |  | [GroupMasterMode](MA3-Enums#groupmastermode) |
| `SHOWCONNECTORS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LOADFIXTURELIBRARYMA` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LOADFIXTURELIBRARYUSER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LOADFIXTURELIBRARYSHARE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FIXTURELIBRARYSHOWCHANNELMAP` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `FIXTURELIBRARYCHANNELSORT` | UInt32 |  | [FixtureLibraryChannelSort](MA3-Enums#fixturelibrarychannelsort) |
| `DMXTESTERADDRESSMODE` | UInt32 |  | [DmxTesterAddressMode](MA3-Enums#dmxtesteraddressmode) |
| `DMXTESTERRETAINMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DMXTESTERMODE` | UInt8 |  | [DmxTesterMode](MA3-Enums#dmxtestermode) |
| `DMXTESTERTESTVALUE` | Int16 |  |  |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovement](MA3-Enums#gridcursormovement) |
| `ENCODERLINKSTATUSVALUES` | Custom |  |  |
| `ENCODERLINKSTATUSTIMING` | Custom |  |  |
| `ENCODERLINKSTATUSPHASER` | Custom |  |  |
| `ENCODERLINKSTATUSPHASERBAR` | Custom |  |  |
| `SCREENSHOTENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `UPDATEMENUPRESETOPTIONSEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `UPDATEMENUCUEOPTIONSEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFICATIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOTIFICATIONMODE` | UInt8 |  | [NotificationType](MA3-Enums#notificationtype) |
| `KNOCKINMIB` | UInt8 |  | [KnockInMIB](MA3-Enums#knockinmib) |

## UserProfiles

Container with no properties of its own beyond the common ones. Its children are: [UserProfile](MA3-Properties#userprofile).

## Users

Container with no properties of its own beyond the common ones. Its children are: [User](MA3-Properties#user).

## ValueRadioControl

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `TARGET` | Handle |  |  |
| `PROPERTY` | String |  |  |
| `SYSTEM` | String |  |  |
| `SHOWLABEL` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWVALUE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SHOWOBJECTAPPEARANCE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PREFEREVALUETEXT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DATAASIS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `AUTOHIDE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDIRECTEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUEAUTOADJUST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DIRECTPROPERTY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `CHARACTION` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `UNDO` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `VALUETEXTSHADOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `IGNOREACTIVEFORENUMS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `LABELAREAHEIGHT` | Int16 |  |  |
| `LABELAREAMARGINS` | 4Ints |  |  |
| `VALUEAREAMARGINS` | 4Ints |  |  |
| `VALUETEXTCOLOR` | Handle |  |  |
| `VALUEACTIVETEXTCOLOR` | Handle |  |  |
| `VALUEALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `VALUEALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONACTIVE` | Texture |  |  |
| `ICONINACTIVE` | Texture |  |  |
| `SETICONASACTIVEINACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EDITNEWOBJECT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEGRIDCOLOR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USETARGETLIST` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `USEANSI` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ARRAYINDEX` | Int32 |  | [Index](MA3-Enums#index) |
| `VALUEROLE` | UInt8 |  | [ValueRole](MA3-Enums#valuerole) |
| `TRIGGERINDIRECTINITLEVEL` | UInt8 |  | [ChangeLevel](MA3-Enums#changelevel) |
| `SHOWVALUEHINT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `MAXVALUECHARCOUNT` | UInt32 |  |  |
| `ONTARGETCHANGED` | Signal |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `NONEMPTYINDICATORCOLOR` | Handle |  |  |
| `VALUE` | String |  |  |
| `SELECTEDICON` | Texture |  |  |
| `DESELECTEDICON` | Texture |  |  |
| `SELECTEDICONCOLOR` | Handle |  |  |
| `DESELECTEDICONCOLOR` | Handle |  |  |

## Variables

Container with no properties of its own beyond the common ones.

## VideoPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [VideoPoolAction](MA3-Enums#videopoolaction) |

## VideoPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Videos

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `POOLOBJECTCONTENTSIZELIMITATION` | Int64 | yes |  |

## View

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `SCREENCONTENTDISPLAY1` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY2` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY3` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY4` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY5` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY6` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTDISPLAY7` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SCREENCONTENTMASK` | UInt32 |  |  |
| `REQUESTEDW` | Int16 |  | [RequestedSize](MA3-Enums#requestedsize) |
| `REQUESTEDH` | Int16 |  | [RequestedSize](MA3-Enums#requestedsize) |

## View3DSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `DESIREDUIFPS` | UInt8 |  |  |
| `DGBUFFEROPTIMIZATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MULTIBEAMBORDERSMOOTHNESS` | Float |  |  |
| `TRIANGLECALIBRATIONFACTOR` | Float |  |  |
| `PLANARSELECTIONLINES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `RENDERMESHANIMATIONVERTICES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `RENDERDEBUGSPHERES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `RENDERANIMATIONTIMES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWUNIFORMBUFFERSTATISTICS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MULTIBEAMBLUR` | Float |  |  |
| `DYNAMICGOBORESOLUTION` | UInt16 |  |  |
| `BEAMFRUSTUMSRENDER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SETUP` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONMODE` | Int8 |  | [SelectionMode](MA3-Enums#selectionmode) |
| `SELECTIONALLOWENVIRONMENTOBJECTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TIMING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STATISTICS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ANTIALIAS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `PARALLEL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `RENDERGBUFFERTEXTURES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `DISABLECALIBRATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `DRAWRUBBERBANDMATRICKS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `PRISMLINES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MARKUNPATCHED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `POINTOFORIGIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSELECTION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `RENDERENVIRONMENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUBFIXTURESUPPORTDURINGPROJECTIONSELECTION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTFIXTUREBYSPOTLABEL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `AXISLINES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AXISLINESKINEMATICCHAIN` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BOUNDINGBOXES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHADOWMAPSTATISTICS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEBEAMCOLORINFORMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `DRAWMARKERBOUNDARIES` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MODELGROUPSTATISTICS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POINTLIGHTCOLOR` | Custom |  |  |
| `AMBIENTLIGHTCOLOR` | Custom |  |  |
| `BACKGROUNDCOLOR` | Custom |  |  |
| `LABBACKGROUNDCOLOR` | Custom |  |  |
| `LABTEXTCOLOR` | Custom |  |  |
| `LABELBACKGROUNDTRANSPARENCY` | Float |  |  |
| `LABELTEXTTRANSPARENCY` | Float |  |  |
| `ARRANGEMENTALPHA` | Float |  |  |
| `CAMERA` | Handle |  |  |
| `RENDERQUALITY` | Handle |  |  |
| `STAGE` | Handle |  |  |
| `ARRANGEMENTMARCTYPE` | Int8 |  | [ArrangementMarcType](MA3-Enums#arrangementmarctype) |
| `INPUTCONTROL3D` | Int8 |  | [InputControl3d](MA3-Enums#inputcontrol3d) |
| `BLOOMINTENSITY` | Int8 |  | [BloomIntensity3d](MA3-Enums#bloomintensity3d) |
| `BEAMLINESFADEOUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRIORITY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `WIREFRAMED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SILHOUETTES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CULLSHADOWS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHADOWTRANSPARENCY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWFPS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NATIVECOLORS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DEFERREDDEVMODE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `LENSSHADING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `BEAMINTENSITY` | Float |  |  |
| `SPOTINTENSITY` | Float |  |  |
| `CAMERAANIMATIONSPEEDMETERSEC` | Float |  |  |
| `CAMERAANIMATIONSPEEDDEGREESEC` | Float |  |  |
| `AMBIENTINTENSITY` | Float |  |  |
| `POINTLIGHTINTENSITY` | Float |  |  |
| `LUMINOUSINTENSITYSPREAD` | Float |  |  |
| `BACKGROUNDINTENSITY` | Float |  |  |
| `STAGEBORDER` | Float |  |  |
| `PROPORTIONALGAIN` | Double |  |  |
| `INTEGRATIONTIME` | Double |  |  |
| `DERIVATIVETIME` | Double |  |  |
| `SHOWLABELBACKGROUND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLABEL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLABFIXTUREID` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLABPATCH` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLABNAME` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLABCIE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWLABONEND` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWENVIRONMENTALLABEL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `TIMESLOTMS` | Float |  |  |
| `LINESOVERLAY` | Int8 |  | [LinesOverlayType](MA3-Enums#linesoverlaytype) |
| `LABMAXCOUNT` | Int32 |  |  |
| `LABONLYSELECTION` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LABSELECTIONPRIO` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWSPOTLABELSUBFIXTUREID` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ARRANGEMENTDEPTH` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RESOURCESTATISTICS3D` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MARKFAULTYMESHES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LABELFONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `LIGHTBEAMOVERDRAWLIMIT` | Int32 |  |  |
| `ENABLEBVHDEBUGGING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWPICKPOINTS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `IGNORESELECTIONRENDERINGORDER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWTOOLBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWPIGTAILS` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEITERATIVERENDERING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `DEVFLAG1` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DEVFLAG2` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DEVFLAG3` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DEVFLAG4` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `DEV1` | Float |  |  |
| `DEV2` | Float |  |  |
| `DEV3` | Float |  |  |
| `DEV4` | Float |  |  |
| `REMOTEVIDEOWAIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `RESETLABELPROPERTIES` | Action |  |  |

## View3DSettingsCollect

Container with no properties of its own beyond the common ones.

## ViewBar

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `DEFAULTMARGIN` | Int16 |  |  |
| `COLUMNS` | Int16 |  |  |
| `ROWS` | Int16 |  |  |
| `CELLWIDTH` | Int16 |  |  |
| `CELLHEIGHT` | Int16 |  |  |
| `BLOCKWIDTH` | UInt32 |  |  |
| `BLOCKHEIGHT` | UInt32 |  |  |
| `EXPANDCONTENT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `DEFAULTMARGINONBORDERS` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ENCODERUSEDISPLAY` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `ROWREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `COLREDUCTIONPOLICY` | Int32 |  | [ReductionPolicy](MA3-Enums#reductionpolicy) |
| `SETROW` | Method |  |  |
| `POOLCOLOR` | Handle |  |  |
| `SIZEX` | UInt8 |  | [PoolSizeFactor](MA3-Enums#poolsizefactor) |
| `SIZEY` | UInt8 |  | [PoolSizeFactor](MA3-Enums#poolsizefactor) |
| `SWIPEMENU` | String |  |  |
| `POOLOBJECT` | Handle | yes |  |
| `NOEMPTYNAMES` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONICON` | Texture |  |  |
| `ONCLICK` | Action |  |  |
| `ONCHAR` | Action |  |  |
| `ONSWIPEMENU` | Action |  |  |
| `POOLSETTINGS` | Handle |  |  |
| `REACTTORECIPEEDIT` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `EMBEDDEDINWINDOW` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `SETTOTOP` | Action |  |  |
| `SCROLLPAGEDOWN` | Action |  |  |

## ViewBarButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `X` | Size |  |  |
| `Y` | Size |  |  |
| `W` | Size |  |  |
| `H` | Size |  |  |
| `ABSRECT` | Custom |  |  |
| `ABSCLIENTRECT` | Custom | yes |  |
| `TEXTURE` | Texture |  |  |
| `FONT` | Font |  |  |
| `LOWDPIFONT` | Font |  |  |
| `TEXT` | String |  |  |
| `TOOLTIP` | String |  |  |
| `HELPTOPIC` | String |  |  |
| `BACKCOLOR` | Handle |  |  |
| `TEXTCOLOR` | Handle |  |  |
| `TEXTSHADOWCOLOR` | Handle |  |  |
| `MIXINBACKCOLOR` | Handle |  |  |
| `HIGHLIGHTEDCOLOR` | Handle |  |  |
| `TEXTVERTICAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTAUTOADJUST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTUNIFORM` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TEXTANSI` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FRAMEWIDTH` | Int16 |  |  |
| `PADDING` | 4Ints |  |  |
| `FOCUS` | UInt8 |  | [FocusPriority](MA3-Enums#focuspriority) |
| `USERRIGHTS` | UInt8 |  | [UserRights](MA3-Enums#userrights) |
| `VISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CANCOEXISTWITHMODAL` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERVISIBLE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ENABLED` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `INTERACTIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `TRANSPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKCLICKTHRU` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USERINTERACTED` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `HASHOVER` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SEPARATOR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `HASPRESSEDANIMATION` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTDRIVEN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTWIDTH` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CONTENTHEIGHT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCECONTENTMIN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `WANTSNUMERICREDIRECT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLOSEACTION` | Int64 |  | [ModalResult](MA3-Enums#modalresult) |
| `AUTOCLOSEVALUE` | Int64 |  |  |
| `UIGROUPID` | Int32 |  |  |
| `LABELLINKHANDLE` | Handle |  |  |
| `IGNOREBACKDROPPADDING` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENT` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MIXINBACKCOLORFROMPARENTRECURSIVE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `USEMIXINBACKCOLORFORMYOWN` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FOCUSSEARCHPOLICY` | UInt64 |  | [FocusSearchPolicy](MA3-Enums#focussearchpolicy) |
| `IGNOREREQUESTEDSIZE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `FORCEENCODERBAR` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `SUPPRESSOVERLAYAUTOCLOSE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `ISCLOSING` | UInt64 | yes | [YesNo](MA3-Enums#yesno) |
| `TEXTSHADOW` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `BLOCKAUTOTARGET` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `MINSIZE` | Custom |  |  |
| `MAXSIZE` | Custom |  |  |
| `ANCHORS` | 4Ints |  |  |
| `SIGNALVALUE` | String |  |  |
| `SIGNALVALUEHOLD` | String |  |  |
| `ALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `TEXTALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `TEXTALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `MARGIN` | 4Ints |  |  |
| `INTERACTIVEAREAEXTENSION` | 4Ints |  |  |
| `SCROLLEVENTVERTICALSCROLLENTITY` | UInt8 |  |  |
| `SCROLLEVENTVERTICALFACTOR` | Float |  |  |
| `PLUGINCOMPONENT` | Handle |  |  |
| `HASFOCUS` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `HIDEFOCUSFRAME` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `APPEARANCESOURCECLASSNAME` | String |  |  |
| `VISIBLEONLYINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEONLYINDEBUG` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKNEAREST` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINALPHA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINBETA` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLEINRELEASE` | UInt64 |  | [YesNo](MA3-Enums#yesno) |
| `CLICKED` | Signal |  |  |
| `CLICKEDLEFT` | Signal |  |  |
| `CLICKEDRIGHT` | Signal |  |  |
| `DOUBLECLICKED` | Signal |  |  |
| `MOUSEENTER` | Signal |  |  |
| `MOUSELEAVE` | Signal |  |  |
| `MOUSEOVERHOLD` | Signal |  |  |
| `MOUSEUP` | Signal |  |  |
| `MOUSEUPLEFT` | Signal |  |  |
| `MOUSEUPRIGHT` | Signal |  |  |
| `MOUSEDOWN` | Signal |  |  |
| `MOUSEDOWNLEFT` | Signal |  |  |
| `MOUSEDOWNRIGHT` | Signal |  |  |
| `MOUSEDOWNHOLD` | Signal |  |  |
| `KEYDOWN` | Signal |  |  |
| `KEYUP` | Signal |  |  |
| `CHARINPUT` | Signal |  |  |
| `TOUCHSTART` | Signal |  |  |
| `TOUCHUPDATE` | Signal |  |  |
| `TOUCHEND` | Signal |  |  |
| `ONLOAD` | Signal |  |  |
| `ONVISIBLE` | Signal |  |  |
| `DESCRIPTIONCHANGED` | Signal |  |  |
| `FOCUSGET` | Signal |  |  |
| `FOCUSLOST` | Signal |  |  |
| `FORCEINTENSITY` | UInt16 |  |  |
| `FOLLOWPREVIEW` | UInt8 |  | [FollowPreview](MA3-Enums#followpreview) |
| `ICON` | Texture |  |  |
| `ICONCOLOR` | Handle |  |  |
| `ICONHOVERCOLOR` | Handle |  |  |
| `ICONSCALE` | Float |  |  |
| `ICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `ICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `ICONOFFSETH` | Size |  |  |
| `ICONOFFSETV` | Size |  |  |
| `TEXTOFFSETH` | Size |  |  |
| `TEXTOFFSETV` | Size |  |  |
| `ACTIVEBACKCOLOR` | Handle |  |  |
| `ACTIVETEXTCOLOR` | Handle |  |  |
| `ACTIVEICONCOLOR` | Handle |  |  |
| `HOTKEY` | Custom |  |  |
| `STATE` | UInt32 |  |  |
| `CONTENTAREAMARGIN` | 4Ints |  |  |
| `IGNOREICONFORTEXTALIGN` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `REFERENCEDTITLEBUTTON` | String |  |  |
| `COLORINDICATOR` | Handle |  |  |
| `ACTIVECOLORINDICATOR` | Handle |  |  |
| `BLINKCOLORINDICATOR` | Handle |  |  |
| `COLORINDICATORHEIGHT` | Int16 |  |  |
| `HIDECOLORINDICATORINTITLEBAR` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `HEADERHEIGHT` | Int16 |  |  |
| `SHOWSELECTED` | Bool |  |  |
| `BLINKACTIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `INDICATORICONAREAMARGINS` | 4Ints |  |  |
| `INDICATORICON` | Texture |  |  |
| `INDICATORICONALIGNMENTH` | UInt8 |  | [AlignmentH](MA3-Enums#alignmenth) |
| `INDICATORICONALIGNMENTV` | UInt8 |  | [AlignmentV](MA3-Enums#alignmentv) |
| `INDICATORICONDISTANCE` | Int16 |  |  |
| `INDICATORICONCOLOR` | Handle |  |  |
| `TEXTLEFTCORNER` | String |  |  |
| `OBJECTINDEX` | UInt32 | yes |  |
| `EDITMIXINBACKCOLOR` | Handle |  |  |
| `EDITMIXINNOTOWNERBACKCOLOR` | Handle |  |  |

## ViewButton

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `OBJECT` | Handle |  |  |

## ViewButtonScreen

Container with no properties of its own beyond the common ones. Its children are: [ViewButton](MA3-Properties#viewbutton).

## ViewButtonScreens

Container with no properties of its own beyond the common ones. Its children are: [ViewButtonScreen](MA3-Properties#viewbuttonscreen).

## Views

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |

## ViewWidget

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `DISPLAY` | UInt32 |  |  |
| `X` | Int16 |  |  |
| `Y` | Int16 |  |  |
| `W` | Int16 |  |  |
| `H` | Int16 |  |  |
| `MINW` | Int16 |  |  |
| `MINH` | Int16 |  |  |
| `MAXW` | Int16 |  |  |
| `MAXH` | Int16 |  |  |
| `PRESETPOOLTYPE` | UInt32 |  | [DynamicPresetPool](MA3-Enums#dynamicpresetpool) |
| `MINSIZETRANSPOSE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SNAPTOBLOCKSIZE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `UIWINDOW` | Handle |  |  |

## VirtualKey

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `CODE` | Int32 |  | [VirtualKeyCode](MA3-Enums#virtualkeycode) |
| `KEYCODE` | Int16 |  | [KeyboardCodes](MA3-Enums#keyboardcodes) |
| `SPECIALCYCLE` | UInt8 |  | [SpecialCycle](MA3-Enums#specialcycle) |
| `REDIRECTKEYCODE` | Int16 |  | [KeyboardCodes](MA3-Enums#keyboardcodes) |
| `REDIRECTCHAR` | String |  |  |
| `TOGGLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ISFADER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NUMERICREDIRECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALWAYSNUMERICREDIRECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REDIRECTWITHSHIFT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REDIRECTWITHCTRL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REDIRECTWITHALT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CANBEPROCESSEDWHILEMODAL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `USEKEYSTATUSFORLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `HELPTOPIC` | String |  |  |
| `LEDTOKEN` | Token |  |  |

## VirtualKeys

Container with no properties of its own beyond the common ones. Its children are: [VirtualKey](MA3-Properties#virtualkey).

## VKValue

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `RELEASE` | String |  |  |
| `PRESS` | String |  |  |
| `DOUBLEPRESS` | String |  |  |
| `HOLD` | String |  |  |
| `AFTERDOUBLEPRESS` | String |  |  |
| `MODIFIER` | Int32 |  | [VirtualKeyCode](MA3-Enums#virtualkeycode) |
| `FIRSTTOKEN` | Token |  |  |
| `LASTOBJECTTOKEN` | Token |  |  |
| `LASTCOMMANDTOKEN` | Token |  |  |
| `EXECUTION` | UInt8 |  | [VirtualKeyExecutionType](MA3-Enums#virtualkeyexecutiontype) |
| `REDIRECTKEYCODE` | Int16 |  | [KeyboardCodes](MA3-Enums#keyboardcodes) |
| `REDIRECTCHAR` | String |  |  |
| `DISPLAYTEXT` | String |  |  |
| `REDIRECTWITHSHIFT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REDIRECTWITHCTRL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REDIRECTWITHALT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALWAYSNUMERICREDIRECT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBER` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `CYCLEONRELEASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `PRESSSYNTAXSTATE` | Int32 |  | [SyntaxState](MA3-Enums#syntaxstate) |
| `RELEASESYNTAXSTATE` | Int32 |  | [SyntaxState](MA3-Enums#syntaxstate) |

## WebServer

Container with no properties of its own beyond the common ones.

## Wheel

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ALLOWSHORTCUT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |

## Wheels

Container with no properties of its own beyond the common ones. Its children are: [Wheel](MA3-Properties#wheel).

## WindowAgendaSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `VIEWMODE` | UInt8 |  | [AgendaViewMode](MA3-Enums#agendaviewmode) |
| `STARTOFWEEK` | Int8 |  | [WeekDay](MA3-Enums#weekday) |
| `SETUP` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FILTERGRID` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TOOL` | UInt8 |  | [AgendaTool](MA3-Enums#agendatool) |
| `VISIBLEDATE` | Custom | yes |  |
| `TOOLACTION` | String | yes |  |
| `SELECTEDAGENDA` | Handle |  |  |
| `SELECTEDDAY` | Custom | yes |  |
| `AGENDASELECTED` | Bool |  |  |
| `DAYSELECTED` | Bool |  |  |
| `JUMPTOTODAY` | Action |  |  |
| `JUMPTOPREVIOUS` | Action |  |  |
| `JUMPTONEXT` | Action |  |  |
| `RESETSELECTEDAGENDA` | Action |  |  |
| `RESETSELECTEDDAY` | Action |  |  |

## WindowAgendaSettingsCollect

Container with no properties of its own beyond the common ones.

## WindowAppearance

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `WINDOWCOLOR` | RGBA8 |  |  |

## WindowInfoSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWTABS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBEREDTAB` | UInt32 |  | [WindowInfoTab](MA3-Enums#windowinfotab) |
| `LINKMODE` | UInt8 |  | [InfoLinkMode](MA3-Enums#infolinkmode) |
| `WINDOWMODE` | UInt8 |  | [InfoWindowMode](MA3-Enums#infowindowmode) |
| `APPEARANCEMODE` | UInt8 |  | [InfoAppearanceMode](MA3-Enums#infoappearancemode) |
| `USETARGETAPPEARANCE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `EDITMODE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `AUTOSCROLL` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOTELABELCOLOR` | RGBA8 |  |  |
| `TARGETNAME` | String |  |  |
| `CHILDNAME` | String |  |  |
| `CHANGEWINDOWMODE` | Action |  |  |
| `CHANGELINKMODE` | Action |  |  |

## WindowInfoSettingsCollect

Container with no properties of its own beyond the common ones.

## WindowPhaserEditorSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRANSPOSED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ADJUSTCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `NOFIXEDCOLUMNS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `MERGECELLS` | UInt32 |  | [SheetSettingsMergeMode](MA3-Enums#sheetsettingsmergemode) |
| `FORCEEXPANDED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `REMEMBERSORTING` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ROWHEIGHTFACTOR` | Float |  |  |
| `COLUMNSCOUNT` | UInt32 |  |  |
| `CONTENTFILTERTYPE` | String |  |  |
| `GRIDCOLUMNCONFIGURATIONTYPE` | String | yes |  |
| `SELECTEDCOLUMNCONFIGURATION` | Handle |  |  |
| `SETALLVISIBLE` | Method |  |  |
| `SETALLINVISIBLE` | Method |  |  |
| `RESETCOLUMNORDER` | Method |  |  |
| `EDITTOOLS` | Int8 |  | [PhaserEditTool](MA3-Enums#phaseredittool) |
| `SHOWBEAMS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ABSOLUTE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ABSRELMODE` | UInt32 |  | [PhaserAbsRelMode](MA3-Enums#phaserabsrelmode) |
| `MODE1D` | UInt32 |  | [PhaserMode1D](MA3-Enums#phasermode1d) |
| `LAYERSHEET` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ATTRIBUTESHEET` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SHOWEMPTYLINES` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `STEPBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LAYERBAR` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `LINEHEIGHT` | Int16 |  | [PhaserLineHeight](MA3-Enums#phaserlineheight) |
| `VIEWMODE` | UInt8 |  | [PhaserViewMode](MA3-Enums#phaserviewmode) |
| `READOUT` | Int8 |  | [ValueReadoutModeAuto](MA3-Enums#valuereadoutmodeauto) |
| `SPEED` | Int8 |  | [SpeedReadoutModeAuto](MA3-Enums#speedreadoutmodeauto) |
| `PRESETREADOUT` | Int8 |  | [PresetReadoutModeAuto](MA3-Enums#presetreadoutmodeauto) |
| `ATTRIBUTES` | UInt8 |  | [AttributeMode](MA3-Enums#attributemode) |
| `ENCODERBAR` | UInt8 |  | [PhaserBars](MA3-Enums#phaserbars) |
| `COLORMODE` | Int8 |  | [ColorDisplayModeAuto](MA3-Enums#colordisplaymodeauto) |

## WindowPhaserEditorSettingsCollect

Container with no properties of its own beyond the common ones.

## WindowScrollPositions

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `SCROLLH` | Custom |  |  |
| `SCROLLV` | Custom |  |  |

## WindowSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |

## WindowSettingsCollect

Container with no properties of its own beyond the common ones.

## WindowTrackpadSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `TRACKPADMODE` | UInt8 |  | [TrackpadMode](MA3-Enums#trackpadmode) |
| `RESOLUTION` | UInt8 |  | [DimmerWheelResolution](MA3-Enums#dimmerwheelresolution) |
| `RESOLUTIONPT` | UInt8 |  | [DimmerWheelResolution](MA3-Enums#dimmerwheelresolution) |
| `TRACKPADPTINVERTMODE` | UInt8 |  | [TrackpadPTInvertMode](MA3-Enums#trackpadptinvertmode) |
| `TRACKPADPTMODE` | UInt8 |  | [TrackpadPTMode](MA3-Enums#trackpadptmode) |
| `TRACKPADTAPFORCLICK` | Bool |  | [YesNo](MA3-Enums#yesno) |

## WindowType

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `WINDOWNAME` | String |  |  |
| `INDEXKEYWORDS` | String |  |  |
| `CATEGORY` | UInt8 |  | [WindowCategories](MA3-Enums#windowcategories) |
| `TYPE` | UInt8 |  | [WindowTypes](MA3-Enums#windowtypes) |
| `MINW` | Int16 |  |  |
| `MINH` | Int16 |  |  |
| `MAXW` | Int16 |  |  |
| `MAXH` | Int16 |  |  |
| `PRESETPOOLTYPE` | UInt32 |  |  |
| `SNAPTOBLOCKSIZE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ICON` | Handle |  |  |

## WindowTypes

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `ICONREFERENCESSET` | Bool |  |  |

## World

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `ACTIVE` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `HASANYMATRICKSDATA` | Bool | yes | [YesNo](MA3-Enums#yesno) |
| `SHUFFLEMODE` | UInt8 |  | [ShuffleMode](MA3-Enums#shufflemode) |
| `INITIALNAME` | String |  |  |
| `INITIALMATRICKS` | Handle | yes |  |
| `X` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Y` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `Z` | Int32 |  | [MatricksIndexNone](MA3-Enums#matricksindexnone) |
| `XBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `YBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `ZBLOCK` | Int32 |  | [MatricksBlockNone](MA3-Enums#matricksblocknone) |
| `XGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `YGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `ZGROUP` | Int32 |  | [MatricksGroupNone](MA3-Enums#matricksgroupnone) |
| `XWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `YWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `ZWINGS` | Int32 |  | [MatricksWingsNone](MA3-Enums#matrickswingsnone) |
| `XWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `YWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `ZWIDTH` | Int32 |  | [MatrixWidthAuto](MA3-Enums#matrixwidthauto) |
| `XSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `YSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `ZSHUFFLE` | UInt32 |  | [MatricksShuffleNone](MA3-Enums#matricksshufflenone) |
| `XSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `YSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `ZSHIFT` | Int32 |  | [MatricksShiftNone](MA3-Enums#matricksshiftnone) |
| `XINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `XINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `YINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINV` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVB` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVG` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ZINVW` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTSTYLE` | UInt8 |  | [MatricksInvertStyle](MA3-Enums#matricksinvertstyle) |
| `INVERTX` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `INVERTZ` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEX` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEY` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `ALIGNRANGEZ` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEFADE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEDELAY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVEPHASE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVESPEED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RELATIVE` | Bool |  | [YesNo](MA3-Enums#yesno) |
| `PHASERTRANSFORM` | UInt32 |  | [PhaserTransformationsShort](MA3-Enums#phasertransformationsshort) |
| `FADEFROMX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOX` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOX` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOX` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOX` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOY` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOY` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOY` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOY` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `FADEFROMZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `FADETOZ` | Int64Time |  | [TimeNoneSwapFade](MA3-Enums#timenoneswapfade) |
| `DELAYFROMZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `DELAYTOZ` | Int64Time |  | [TimeNoneSwapDelay](MA3-Enums#timenoneswapdelay) |
| `SPEEDFROMZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `SPEEDTOZ` | Int64Time |  | [TimeNoneSwapSpeed](MA3-Enums#timenoneswapspeed) |
| `PHASEFROMZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `PHASETOZ` | Int32 |  | [PhaseValueNone](MA3-Enums#phasevaluenone) |
| `SPEEDMASTEROVERRIDE` | UInt32 |  | [SpeedMasterMtxOverride](MA3-Enums#speedmastermtxoverride) |
| `DOSHUFFLE` | Action |  |  |
| `MEMORYTYPE` | UInt8 | yes | [GroupMemoryType](MA3-Enums#groupmemorytype) |
| `MOVEGRIDCURSOR` | UInt8 |  | [GridCursorMovementGroup](MA3-Enums#gridcursormovementgroup) |
| `PRESERVEGRIDPOSITIONS` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `SELECTIONDATA` | Custom |  |  |
| `ATTRIBUTES` | Custom |  | [YesNo](MA3-Enums#yesno) |
| `MODE` | UInt8 | yes |  |
| `SELECTION` | UInt8 |  | [StrictNormalMode](MA3-Enums#strictnormalmode) |
| `HASACTIVEATTRIBUTEFILTER` | Bool | yes | [YesNo](MA3-Enums#yesno) |

## WorldPoolSettings

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `GUID` | Custom |  |  |
| `SCRIBBLE` | Handle |  |  |
| `APPEARANCE` | Handle |  |  |
| `TAGS` | Custom |  |  |
| `PREVIEWCOPY` | Handle | yes |  |
| `PREFERENCEHANDLE` | Handle |  |  |
| `FONTSIZE` | UInt8 |  | [FontSizes](MA3-Enums#fontsizes) |
| `SHOWTITLEBAR` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `FOLLOWPREVIEW` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `VISIBLETITLEBUTTONS` | Custom |  |  |
| `REQUESTDEFAULTTITLEBUTTONS` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
| `TITLEBUTTONMASK` | String |  |  |
| `SHOWEMPTY` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLOR` | RGBA8 |  |  |
| `EMPTYCOLOR` | RGBA8 |  |  |
| `FORNONECOLOR` | RGBA8 |  |  |
| `FORSOMECOLOR` | RGBA8 |  |  |
| `FORALLCOLOR` | RGBA8 |  |  |
| `SHOWBOTTOMMENU` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `RIGHTCLICKTOEDIT` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `OBJECTACTIONENABLED` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `POOLCOLUMNSCOUNT` | UInt32 |  | [DefinedPoolColumns](MA3-Enums#definedpoolcolumns) |
| `DATAPOOL` | Handle |  |  |
| `POOLTYPE` | UInt8 |  | [Pooltype](MA3-Enums#pooltype) |
| `EXECUTORSTYLE` | UInt32 |  | [YesNo](MA3-Enums#yesno) |
| `ACTION` | UInt8 |  | [WorldAction](MA3-Enums#worldaction) |

## WorldPoolSettingsCollect

Container with no properties of its own beyond the common ones.

## Worlds

| Property | Type | Read-only | Values |
|---|---|:-:|---|
| `DEFAULTSLOADED` | UInt8 |  | [YesNo](MA3-Enums#yesno) |
