## Socket Connection Protocol Documentation

### Server Protocol Overview
*Note: This documentation covers the in-development version in my private repository*

#### Connection Establishment

1. **TCP Connection Phase**
   - Client sends TCP connection request to server containing [nickname, authentication code (auth)]
   - Server verifies the nickname is not already connected (with potential future verification of ownership rights)
   - Server creates a ClientCommunicator object (address, nickname, auth) and awaits UDP connection
   - *Note: The ClientCommunicator object remains inactive until UDP connection is established*

2. **UDP Connection Phase**
   - Client sends UDP connection request to server containing [nickname, auth]
   - Server validates nickname has correct authentication code
   - Server adds the UDP address to the associated ClientCommunicator
   - ClientCommunicator becomes active and begins:
     - Processing TCP messages
     - Receiving UDP messages (caught centrally and routed to the appropriate ClientCommunicator by UDP address)

#### Game Communication Cycles

##### TCP Game Cycle
- Client requests world data as needed
  - Server responds with data relevant to current player position
- Server sends block updates
- Server periodically sends entity positions via TCP to ensure delivery
- Server transmits entity properties (player held items, new entities, removed entities)

##### UDP Game Cycle
- Client sends input commands
- Server transmits player movement data
- Server broadcasts entity movement information