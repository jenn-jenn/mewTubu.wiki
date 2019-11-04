``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "user1",
        email: 'user1@gmail.com'
      },
      2: {
        id: 2,
        username: "user2",
        email: 'user2@gmail.com'
      },
      3: {
        id: 3,
        username: "user3",
        email: 'user3@gmail.com'
      }
    }, 
    videos: {
      1: {
        id: 1,
        title: "Longboard Dancing Basics",
        description: "Basics of longboard dancing, how to start",
        authorId: 1
      },
      2: {
        id: 2,
        title: "Longboard Practice - Pushing and Carving",
        description: "How to push and carve",
        authorId: 1
      },
      3: {
        id: 3,
        title: "Longboard Practice - Stopping",
        description: "Ways of stopping",
        authorId: 1
      },
      4: {
        id: 4,
        title: "Pivot, Cross Step, 180 Step, Peter Pan",
        description: "Learn these beginner tricks",
        authorId: 2
      }
    }, 
    likes: {
      20: {
        userId: 1,
        videoId: 4
      },
      21: {
        userId: 2,
        videoId: 3
      },
      22: {
        userId: 3,
        videoId: 1
      }
    },
    dislikes: {},
    comments: {
      1: {
        id: 1,
        body: "What's the best way to balance?",
        authorId: 2,
        videoId: 1
      },
      2: {
        id: 2,
        body: "How to pick a board for beginner?",
        authorId: 1,
        videoId: 1
      },
      3: {
        id: 3,
        body: "Carving is fun!",
        authorId: 2,
        videoId: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [],  
    videoForm: ["Video description cannot be blank"]
  }, 
  session: {
    currentUserId: 1
  }
}