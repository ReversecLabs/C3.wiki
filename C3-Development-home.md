# This wiki is NOT the final C3 Wiki, only loose collection of drafts. Everyone is allowed and encouraged to add content.

TODOs:
- Explicitly state somewhere about that Gateway <-> Controller port need not be forwarded/opened if both run on the same machine.
- Dockerised release.
- Pending Commands and overall how Commands (don't) work (yet).
- OneDrive: error 429 if running >= xxx instances on one machine with one token.
- How to reset Controller, Gateway.
- MTU: Minimal length of any packet in C3 is 64Bytes. Channel needs to be able to send at least this portion of data. Receiver will ignore shorter chunk. Sender will resend this portion of data in next attempt. This behavior does not affect complete packets, that are shorter than 64 bytes
- We should also document the maximum relays you should run through an external channel (eg slack, ews etc) before rate limiting becomes excessive. For example I believe Slack maxes out around 50, at which point you need to generate a new api token
- "MB-013: I'd like to be able to move nodes in the Backend Web UI graph by clicking them and dragging around." -> tell somewhere in documentation that it's already possible - when treeView is off.
