To-Do
=====

- [x] Define packet structure
- [ ] Define Server functionality
- [ ] Implement Communication channels between server and client
- [ ] Build client GUI with embedded video page
- [ ] Server keeps clients in sync with the video
- [ ] Server sends broadcasts(multicasts?) timestamps of video to all clients at a consistent time interval that is TBD
- [ ] Server must maintain a queue of videos that will be added to and removed from
- [ ] Client must be able to send a data to server requesting a video be added to queue, in the form of partial URL or something
- ?[ ] Client GUI displays the current queue of videos to be played next
- [ ] Via GUI Clients must have ability to vote to skip current song. # of votes to actually skip TBD?
- ?[ ] Client GUI has Chat area
- ?[ ] Server handles simple client "chat" data by storing data in some sort of structure like a limited array or dynamic scalable backend database like Cassandra. lol idk DL recommended that but I'm for something simple, like an array that just removes the older "chats" to enter new ones.
- ?[ ] Server will send the stored chat data structure to the client periodically, probably every time the Server receives and adds a new chat.
- ?[ ] Client GUI should have some simple area, a ChatBox, where the chats will be displayed, organized by timestamp (id assume)
- ?[ ] Client GUI ChatBox will have a input form (Or whatever relevant feature offered by GUI). ChatBox submission sends chat data to server.