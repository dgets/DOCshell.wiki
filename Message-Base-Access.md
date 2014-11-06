# dmbase.js
## Notes

At this point, all of the message base functionality is located in this file.  I am planning on breaking it up in the future, however, as it's growing a bit difficult to handle at this point on the console based machine that I'm doing development on, at over 550 lines.

## Layout

Needs substantial revision as far as the OO layout.  Currently everything is located within the msg_base highest level object in the file.  Ideas for breaking it down involve pulling out the message read handling issues, the associated functionality (non-message related options available at the sub-menu), and other tangental functionality and locating them in sub-objects or different objects all together as applicable.

### Current OO Structure of `msg_base`
#### Properties

*  `menu`
* `mprompt`
* `sprompt`

#### Methods

* `handler()`
* `listKnown()`
* `dispMsg()`
* `dispNewMsgHdr()`
* `dispSaveMsgPrompt()`
* `addMsg()`
* `mWrite()`
* `newScan()`
* `scanSub()`
* `uniMsgRead()`

#### Sub-Objects
* `read_cmd`

##### Properties
* `rcMenu`

##### Methods
* `rcChoice()`