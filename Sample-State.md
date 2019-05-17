```js
{
  entities: {
    users: {
      7: {
        id: 7,
        username: "bamorgan13",
        joinedServerIds: [1, 2, 3, 17]
      },
      12: {
        id: 12,
        username: "zegyr",
        joinedServerIds: [4]
      }
    },
    servers: {
      1: {
        id: 1,
        name: "App Academy",
        ownerId: 1,
        channelIds: [1, 2]
      },
      2: {
        id: 2,
        name: "Magic the Gathering: Arena",
        ownerId: 3,
        channelIds: [3, 4]
      },
      3: {
        id: 3,
        body: "Everyday Room",
        ownerId: 6,
        channelIds: [7]
      }
    },
    channels: {
      1: {
        id: 1,
        name: "Welcome",
        postIds: [1, 2, 4]
      },
      4: {
        id: 4,
        name: "Deck Building",
        postIds: [8, 13, 20, 25]
      }
    },
    posts: {
      1: {
        id: 1,
        body: "Welcome to the App Academy server!",
        authorId: 1,
        timePosted: "12:00PM EDT, May 25, 2019",
        reactions: { 👍: [1, 4] }
      },
      8: {
        id: 8,
        body: "What decks have you guys been playing lately?",
        authorId: 5,
        timePosted: "10:30AM EDT, May 29, 2019",
        reactions: { 👍: [6, 12, 17], 🍔: [3] }
      }
    }
  },
  ui: {
    loading: true/false,
    theme: "dark"
  },
  errors: {
    session: ["Invalid login credentials"],
    post: ["Post must have a body"]
  },
  session: { currentUserId: 2 }
}
```

// Reactions are nested under posts, housing a key of the reaction emoji pointing to an array of userIds that reacted with indicated reaction