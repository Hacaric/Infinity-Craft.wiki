### This is for indev version in my private repo
## Server protocol
*Notice: I am creating my own server using socket lib*
1. Client sends TCP connection request to server - [nickname, authentification code (auth)]
2. Server checks if username is not connected (it may check if player is owner in future)
3. Server creates ClientComunicator object (address, nickname, auth) and waits for for UDP connection
4. Client sends UDP connection request to server - [nickname, auth]
5. Server checks if nickname has correct auth and adds address to ClientComunicator
6. Game cycle (TCP):
- Client requests world data if needed
- |->Server responds with data corresponding to current player position
- Server sends block updates
- Sometimes server sends entity positions by TCP to ensure delivery
- Server sends entity properties (player held item, new entities, removed entities)
7. Game cycle (UDP):
- Client sends input
- Server sends player movement
- Server sends entity movement

