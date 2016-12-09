## Roadmap for next release:

1. ~~design of statistics sheet~~
2. ~~handling of statistics sheet~~
3. new sub-menu with mini-FABs (floating action buttons)
4. fix interaction between notification and tabbed interface


### POSSIBLE APP STATES
**track not visible, no recording**
* notification: gone
* main FAB: white dot
* main FAB action: start recording, show notification, change main FAB: red dot

**active recording**
* notification: red dot
* main FAB: red dot
* main FAB action: stop recording, change notification: download, change main FAB: download

**track visible, no recording**
* notification: download
* main FAB: download
* main FAB action: show **FAB sub menu** -> "clear", "save and clear"
