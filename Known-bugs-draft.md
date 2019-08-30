## Known bugs and limitations of C3 Release 1.0.
-  Using "Input ID" and "Output ID" argument names is required (beside putting them in an array) in JSON returned by GetCapability() method of a Channel, to enable Negotiation version of the Channel and turn on complementary Channel creation features.
- Relay's activity indicators (green/yellow/gray circles in the center part of their icons) might be invalid.
- Sometimes Cobalt Strike becomes unresponsive after downloading files larger than c.a. 1 MiB.
- Sending "Close" Command to the Beacon Peripheral doesn't free its memory and leaves one zombie thread.