# Server
The server encapsulates all the processes necessary to run the interactive simulation in shared servers. We see the servers as the core source of truth of the simulation; clients will synchronize to the server's simulation.

The server is a number of C# [GRPC](https://grpc.io/) services and databases. For development, we use [SQLite](https://system.data.sqlite.org) for our database backend to minimize setup, but use [MySql](https://www.mysql.com/) for production instances.

# Client
The client is the program which runs on the user's computer. It doesn't have any authority over the simulation but is instead seen as a portal to present a view of the server's simulation state and allow the user to pass commands to entities in the simulation which they have ownership over. To compensate for latency, the client will also try to best predict the current state of the simulation and adjust accordingly if a discrepancy arises.

The client is written in C# and the rendering engine is based on DirectX. Like the server, we utilize [GRPC](https://grpc.io/) to communicate with the servers.

# Web
In addition to the server and client, we need interfaces to view and manage the different states of the simulation and server data. This includes moderator activity as well as monitoring the performance and making adjustments to the simulation state.

The web servers are written in [Node.js](https://nodejs.org/) and [React](https://reactjs.org/). The servers interact with the servers utilizing GRPC.