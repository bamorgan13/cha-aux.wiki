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
        serverId: 1,
        postIds: [1, 2, 4]
      },
      4: {
        id: 4,
        name: "Deck Building",
        serverId: 2,
        postIds: [8, 13, 20, 25]
      }
    },
    posts: {
      1: {
        id: 1,
        body: "Welcome to the App Academy server!",
        authorId: 1,
        channelId: 1,
        timePosted: "12:00PM EDT, May 25, 2019",
        userReactions: [1, 2]
      },
      8: {
        id: 8,
        body: "What decks have you guys been playing lately?",
        authorId: 5,
        channelId: 4,
        timePosted: "10:30AM EDT, May 29, 2019",
        reactions: []
      }
    },
    reactions: {
      1: {
        name: "dance"
      },
      2: {
        name: "hungry"
      }
    },
    userReactions: {
      1: {
        id: 1,
        reactionId: 2,
        userId: 1,
        postId: 1
      },
      2: {
        id: 2,
        reactionId: 4,
        userId: 1,
        postId: 1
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

// userReactions connect a user to the specific reaction they are attaching to a post. Reactions hold the name and image of the reaction. Posts hold the id of userReaction in order to display all reactions associated with the post.