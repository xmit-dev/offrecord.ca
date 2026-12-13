# OffRecord

[cc.me Rooms](https://cc.me/rooms) replaces the OffRecord frontend. Browsers
carry the room fragment across the `offrecord.ca` redirect. Rooms on cc.me
start with fresh chat history in the cc.me database.

After cc.me serves `/rooms`, publish the redirect from the repository root
with `xmit offrecord.ca frontend/public`.
