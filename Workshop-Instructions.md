## Purpose
The purpose of this workshop is to introduce participants to the GraphQL-Ruby and Apollo frameworks. A simple idea
board example application has been started to provide a sandbox for end-to-end development practice. We will discuss
common usage and best practices where applicable.

## Getting Help
If you find yourself behind, no worries! Ask any public facing questions in the slack channel or out loud (which may be
a little weird remotely but that's ok!). You can also DM Aaron or Emerson if you need to, and we'll try our best to 
help everyone as much aas we can. There are also docs!
- [Apollo Docs](https://www.apollographql.com/docs/react/)
- [GraphQL-Ruby](https://graphql-ruby.org/getting_started.html)

## The Project
Installation and run-time instructions can be found in the README. Idea-board is a Rails application with a React/Apollo
client. The rails controllers, models, and public views are provided and can be found in the `app` directory. Client 
code can be found in`app/javascript` and the code that we're most interested in lives in `app/javascript/idea_board`. The
React components for the UI have also been provided, and the task for the student is to fill the data gap between the 
models responsible for persisting data and the client-side views. We'll be modeling the project behavior after the
Feedback tool we're currently using for tracking ideas:
https://feedback.userreport.com/93fd3795-a01c-49d1-b598-2247c441a35d/#ideas/recent

## Getting started
- Follow the README instructions for setting up the project.
- Check that the app is available at `localhost:3000`. You should see a login button, an Add Idea button, and the message
  "There aren't any ideas yet!". We'll be fixing that soon!
- Open Playground, an API testing app for querying the GraphQL endpoints, at `localhost:3000/playground`.
- Validate that the server is responding correctly by testing the `ping` endpoint. Simply add `{ ping }` to the query
  window and press play. The server should respond with "pong" data.
- Pause here and we'll go over some of the project specifics.
- [Move on to Step 1!](https://github.com/aaronpanch/idea-board/wiki/Step-1:-Ask-the-Right-Questions)