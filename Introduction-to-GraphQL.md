In this mini write-up. We'll offer a _practical_ overview of GraphQL.

## The Playground

The GraphQL playground is a great way to start playing with GraphQL.  In it, you can make both queries and mutations just like a client application would.

To start, navigate to http://localhost:3000/playground

The view is roughly split into two panes (there are a couple more we'll cover later).
1. (Left) Your GQL request
2. (Right) The response

Let's get our first query going.  Copy, paste, and run (by pressing the "Play" button) the following query.

```gql
query Ping {
  ping
}
```

You should see the following response on the right:
```json
{
  "data": {
    "ping": "pong"
  }
}
```

If so, 🎉!