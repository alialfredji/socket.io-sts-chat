# socket.io-sts-chat

A terminal chat built on socket.io: one server, many clients typing in their terminals.

- Small example of a socket.io server and client in Node.js.
- One process runs the server. Every other process joins as a chat client.

## Quick start

```sh
git clone https://github.com/alialfredji/socket.io-sts-chat.git
cd socket.io-sts-chat
yarn install
```

Start the server (listens on `PORT`, default 3000):

```sh
yarn start:server
```

In another terminal, start a client:

```sh
yarn start:client
```

Type a message and press Enter to send it. Type `exit()` to leave.

## Usage

- You only need one server. Clients can connect from anywhere that can reach it.
- Clients connect to `ROOT_URL`. The committed `.env` sets it to `http://localhost:3000`.
- To use a server on another machine, set `ROOT_URL` in `.env.local` (or `.env.override`).
- `yarn start:server:dev` and `yarn start:client:dev` restart on file changes (nodemon).
- The client names you after your terminal session and user, and reads `TERM_SESSION_ID`, which macOS Terminal sets. On other terminals it may crash on start.

Status: experiment from 2019, not maintained.
