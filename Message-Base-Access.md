# dmbase.js
## Notes

At this point, all of the message base functionality is located in this file.  I am planning on breaking it up in the future, however, as it's growing a bit difficult to handle at this point on the console based machine that I'm doing development on, at over 550 lines.

## Layout

Needs substantial revision as far as the OO layout.  Currently everything is located within the msg_base highest level object in the file.  Ideas for breaking it down involve pulling out the message read handling issues, the associated functionality (non-message related options available at the sub-menu), and other tangental functionality and locating them in sub-objects or different objects all together as applicable.

### Current OO Structure of `msg_base`
#### Properties

* `menu` - menu text
* `mprompt` - message read prompt text
* `sprompt` - message entry/save prompt text

#### Methods

* `handler()` - forwards command to the appropriate methods for entry into the message reading routines
* `listKnown()` - lists all known message sub-boards (optionally broken down by message base group)
* `dispMsg()` - displays current message (pause delimited or screendump mode)
* `dispNewMsgHdr()` - displays initial header for a new message composition
* `dispSaveMsgPrompt()` - pretty self-explanatory, don't you think?
* `addMsg()` - handles text entry for a new message to be added
* `mWrite()` - writes a new message from the aforementioned method to the applicable message base
* `newScan()` - handles flow control for sequential scanning for new messages
* `scanSub()` - scans an individual sub-board for new messages
* `uniMsgRead()` - pending

#### Sub-Objects
* `read_cmd` - message read command menu properties & methods

##### Properties
* `rcMenu` - read command menu

##### Methods
* `rcChoice()` - choice handling from the read command menu