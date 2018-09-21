It is local server for creating MVP projects, especially for NaviHackathon.

Getting started
Install JSON Server

`npm install -g json-server`

Start JSON Server

`json-server --watch db.json`
Now if you go to http://localhost:3000/posts/1, you'll get

`{ "id": 1, "title": "json-server", "author": "typicode" }`