# dmbase.js
## Notes

At this point, all of the message base functionality is located in this file.  I am planning on breaking it up in the future, however, as it's growing a bit difficult to handle at this point on the console based machine that I'm doing development on, at over 550 lines.

**NOTE**: This has been broken up more now, and more will be coming in the future.

## Layout

Needs substantial revision as far as the OO layout.  Currently everything is located within the msg_base highest level object in the file.  Ideas for breaking it down involve pulling out the message read handling issues, the associated functionality (non-message related options available at the sub-menu), and other tangental functionality and locating them in sub-objects or different objects all together as applicable.

### Current OO Structure of `msg_base`
#### Properties

* `log_header` - for tagging log files appropriately when the keystroke commands are not at the primary menu level
* `menu` - end of message/finished reading menu

#### Methods
**NOTE**: Due to restructuring, many of these methods have been placed (inappropriately) into the _entry_level_ sub-object; this will be fixed soon.

* `handler()` - forwards command to the appropriate methods for entry into the message reading routines
* `listKnown()` - lists all known message sub-boards (optionally broken down by message base group)
* `dispMsg()` - displays current message (pause delimited or screendump mode)
* `dispNewMsgHdr()` - displays initial header for a new message composition
* `scanSub()` - scans an individual sub-board for new messages
* `doMPrompt()` - do end of message prompt with dynamic values inserted that were not available w/static property attributes

#### Sub-Objects
* `entry_level` - methods utilized when dropping through the main menuing system

##### Properties
* `handler` - is passed the keystroke command and activates the appropriate method accordingly
* `rcMenu` - read command menu

##### Methods
* `rcChoice()` - choice handling from the read command menu