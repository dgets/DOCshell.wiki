This page is for documenting the control flow for the process of scanning for new messages.

1. _ddoc2.js_ - entry point found in primary flow control; any of the appropriate keystrokes will be passed on via ``msg_base.entry_level.handler(uchoice);``
2. _dmbase.js_ - ``msg_base.entry_level.handler()`` passes off control (for the keystroke _n_) to ``msg_base.readNew()`` (which needs to be moved to within ``msg_base.read_cmd``)
3. _dmbase.js_ - ``msg_base.readNew()`` passes off control to ``scanSub()``, provided ``msg_area.sub[bbs.cursub_code].scan_ptr < mBase.total_msgs``; NOTE that this is potentially causing issues when the last message is deleted or null
4. _dmbase.js_ - ``msg_base.readNew()``, after ``scanSub()`` has completed its task, calls ``docIface.nav.findNew()``
5. _ddoc2.js_ - ``docIface.nav.findNew()``