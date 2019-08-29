### C3 consists of enormous number of terms. This is a dirty list of C3 definitions.

- `Relays` - C3 stand-alone pieces of C3 Networks. They communicate through `Interfaces`. There are two types of Relays: Gate Relays (a.k.a. Gateways) and Node Relays.
- `Gateway` - a special Relay that controls one C3 Network. It is a bridge that connects and translates communication between UI and the network itself, as well as can communicate with external tools using Connectors. If Gateway is down, whole C3 network is unable to operate. Gateways should always be hosted on attacker's side ("away from victims").
- `Node Relays` - Relays used as C3 implants. Nodes knowledge about network is limited. They can be tasked with staging peripherals, and transporting information from others parts of network.
- `Interfaces` - Interfaces are common names for types registered in C3 that can send and receive data. Interfaces can be divided to Channels, Peripherals and Connectors.
- `Channels` - Types used to transport date between relays. Relay opens channel, and establishes communication with other corresponding channel on other relay. Connection must be unique, channels are working in pairs and do not support one to many transmission.
- `Negotiation Channels` - Special version of channel used to attaching unspecified number of relays to network. When relay that already is part of network receive negotiation protocol, sides will generate and exchange parameters of new connection. Many instances can negotiate parameters at the same time, and all will establish unique connection. Negotiation version  are generated from normal channels, if input and output direction can be clearly distinguished in the channel implementation.  Negotiators can only support negotiation protocol, and will fail to deliver any other packet.
- `Gateway Return Channel (GRC)` - Channel automatically used by relay when it have message ready for gateway. Each Relay must have one GRC. First created channel is set as gateway return channel, but can be changed at any time.
- `Peripherals` - Peripherals are responsible for handling communication outside C3 on target machine e.g manage beacon. Peripheral type declares which Connector type it is working with.
- `Connectors` - Connectors are only available on GateRelay and are used to work with external tools e.g. TeamServer. Connectors are singletons, one instance is responsible for connection with all instances of peripherals across C3 network.
- `Binders` - Binders is common name of Peripherals and Connectors. Each pair Connector - Peripherals is responsible for handling external C2 of some supported tool e.g. Cobalt Strike.
- `Devices` - Devices is common name of Channel and Peripherals. This abstraction is created to generalize interfaces that can be used on NodeRelays. They are stored, and accessed by same mechanisms and have dedicated thread to asynchronously fetch data for Relay.
- `DeviceId` - Id generated for each Device in Relay.
- `AgentId` - Id generated for each NodeRelay. Many instances from same executable will have different AgentId, that will be used to address instance after it was accepted in network. 
- `AgentId, BuildId`
- `Routes`

- `Update Delay Jitter`

