# Chattynator

## v2.0.1 (2026-12-14)

- Fix загрузки: `API/Modifiers.lua:7` падал с `attempt to call field 'ContinueOnAddOnLoaded'
  (a nil value)`. `Core/Compat.lua` кладёт хелпер на приватную таблицу аддона, а `API/Main.lua`
  создаёт новую глобальную `Chattynator` — хелпер теперь переносится в неё.
- Полная проверка кода: 41 файл, 13 113 строк, синтаксис чистый, файлов вне `.toc` нет.
  Вызовы отсутствующих в 7.3.5 имён (`C_AddOns`, `Enum`, `C_ChatInfo`, `C_Texture`,
  `GetNumRaidMembers`) закрыты шимами `Compat.lua` или проверками на `nil`.

## v2.0.0 (2026-12-11)

Порт для WoW 7.3.5 (Legion, `Interface: 70300`), ruRU.

- Убран тэйнт: аддон больше не пишет в клиентские таблицы (`RAID_CLASS_COLORS`, `Enum`,
  `C_ChatInfo`, `ChatFrameUtil`, `ColorMixin`, `CallbackRegistryMixin`). Отсутствующие
  в 7.3.5 имена получают аддон-локальные заглушки. Попап `ADDON_ACTION_BLOCKED` не появляется.
- Системные сообщения (`CHAT_MSG_SYSTEM`) идут в чат мимо фильтров канала.
- Fix Copy Chat: окно падало в `OnLoad` на близзовских `ButtonFrameTemplate_HidePortrait`
  и `HideButtonBar`; теперь вызываются методы билдера с запасным вариантом.
- Новое: антиспам. Список фраз в настройках (вкладка «Антиспам»), совпадение — подстрока
  без учёта регистра, работает и для кириллицы. По умолчанию скрывается «Дозорный пункт».
- Fix 7.3.5: свои шимы вместо удалённых глобалов (`DynamicResizeButton_Resize`,
  `PanelTopTabButtonTemplate`), пути в TOC через `\`.

## [v1.0.5](https://github.com/srhinos/Chattynator-Ascension/tree/v1.0.5) (2026-07-24)
[Full Changelog](https://github.com/srhinos/Chattynator-Ascension/compare/v1.0.4...v1.0.5) [Previous Releases](https://github.com/srhinos/Chattynator-Ascension/releases)

- Fix for Unnumbered Channels, ElvUI, and instance slash command (#9)  
    * Fix Newcomers (channel 0) being unfilterable  
    - Register channels the server pushes but never adds to the client's display  
      channel list. Without an entry in channelMap their messages had no channel  
      info, so the tab filter always showed them and the dropdown had no checkbox.  
    - Name them from the event's channel string ("0. Newcomers"), falling back to  
      the base name, GetChannelName, then "Channel <n>".  
    - Start the filter dropdown loop at index 0 instead of 1.  
    - Close the dropdown popup when its owner hides; it's a UIParent-level  
      singleton, so closing the settings dialog used to strand it on screen.  
    * Fix ElvUI skin, add missing chat buttons, and settings tab naming  
    * Fix ElvUI login timing + button press-nudge, and open the colour picker to channel 0  
    * Route battleground chat to custom tabs by offering the BATTLEGROUND group in the filter  
    * Add retail-style /i that swaps the edit box to the current group channel on space  
    ---------  
    Co-authored-by: Kyle <kylef000@users.noreply.github.com>  
    Co-authored-by: ThatGuyJon <54686106+ThatGuyJon@users.noreply.github.com>  