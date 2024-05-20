```js
{
  users: {
    1: {
      id: 1,
      username: "aggi",
      email: "aggi@gmail.com",
    },
    2: {
      id: 2,
      username: "moni",
      email: "moni@gmail.com",
    },
    3: {
      id: 3,
      username: "lilly123",
      email: "lillyx@gmail.com",
    }
  },
  connections: {
    1: {
      id: 1,
      username: "aggi",
      email: "aggi@gmail.com",
      connectionId: 2      
    },
     2: {
      id: 2,
      username: "aggi",
      email: "aggi@gmail.com",
      connection_id: 3      
    }, 
  },
  posts: {
      1: {
          id: 1, 
          body: "Essential Skills for a Full Stack Developer in 2024",
          authorId: 2
      },
      2: {
          id: 1, 
          body: "Why Continuous Learning is Key to Career Growth",
          authorId: 2
      },

  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```