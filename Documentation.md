#### In-Development Version (Private Repository)

### Server Protocol

**Note:** This protocol is for my custom server using the `socket` library.

1. The client sends a TCP connection request to the server containing:
   - **Nickname**
   - **its UDP port (ip remains same)**
   - **Authentication code (auth)**

2. The server verifies that the username is not already connected. *(In the future, it may also check if the player is the owner of nickname.)*

3. The server creates a `ClientCommunicator` object with the following attributes:
   - **Address**
   - **Nickname**
   - **Auth**  
   The server then waits for a UDP connection. *(At this stage, the `ClientCommunicator` object remains inactive until the UDP connection is established.)*

4. The client sends a UDP connection request to the server containing:
   - **Nickname**

5. The server verifies that the nickname and port are correct, then adds the client’s UDP address to the corresponding `ClientCommunicator` object. *(At this point, the `ClientCommunicator` becomes active and starts receiving TCP messages. UDP messages are handled centrally and forwarded to the appropriate `ClientCommunicator` based on the message’s UDP address.)*

### Game Cycle

#### **TCP Communication:**
- The client requests world data when needed.
  - → The server responds with data relevant to the player’s current position.
- The server sends block updates.
- Occasionally, the server sends entity positions via TCP to ensure reliable delivery.
- The server transmits entity properties, including:
  - Player’s held item
  - Newly spawned entities
  - Removed entities

#### **UDP Communication:**
- The client sends player input.
- The server sends player movement updates.
- The server sends entity movement updates.


*This text has been refined using AI assistance to improve grammar and structure.*  
