After [Implementing first type](https://github.com/aaronpanch/idea-board/wiki/Step-2:-Your-First-Type), we have data available to the client. Now we need to feed it to our React components and get it in front of users!

## Idea Index Page
The first thing we would like to do is have the ability to display a list of Ideas. If you're a little bhind on getting the server-side of the app completed, you can check out the start-here-client branch for a complete server and client that uses sample data. 

In the `app/javascript/idea_board/components/IdeaIndex.js` file you can see our import of sample data:

```javascript
import ideas from "../sample_ideas";
```

The block of code below iterates over the sample ideas and sends their information to the IdeaCard component.

```javascript
{ideas.length ? (
  ideas.map(idea => <IdeaCard key={idea.id} {...idea} />)
) : (
  <p className="text-center m-4">There aren't any ideas yet!</p>
)}
```

Our job is to use an Apollo hook to populate this ideas list. For this, we will use the `useQuery` react hook provided by Apollo. But first, we need to define our queries so that the hook knows _how_ to ask for the list.


