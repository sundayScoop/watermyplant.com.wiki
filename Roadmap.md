1. Basic .NET webapp that enables video streaming of a locally stored mp4 file.
2. Implement video streaming capability on web app (using HLS). Get stream from laptop camera. Implement proper video streaming factory and interface.
3. Decide on what platform to build client streamer (client will stream to server lol for security - I don't want an exposed home IP).
4. Build client streamer with camera.
5. Develop interface + authentication of client. Should I use custom authentication or client SSL cert?

By this point we should have a website at watermyplant.com that simply shows a live stream of my plant. The server is stateless and will only accept a video stream from a client (so cool) that is authenticated with a public key. The client will also be stateless and will be connected to a camera that constantly streams a video of a plant.