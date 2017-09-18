# Sample State

```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        photo_title: "A moment to remember",
        photo_description: "New year celebration with the family"
        author_id: 16,
      },
      2: {
        id: 2,
        photo_title: "Game of thrones season 8",
        photo_description: "Today is a good day"
        author_id: 88,
      },
      3: {
        id: 3,
        photo_title: "World cup",
        photo_description: "GO USA!!!"
        author_id: 105,
      }
    },
    player: {
      id: 1,
      video_url: "coolvideoonline.com"
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        email: "jonedoe@example.com",
        bio: "Born and raised in China."
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        email: "kellycorgi@example.com",
        bio: "I love meeting new friends and traveling to cool places."
      },
      25: {
        id: 25,
        username: "blue_toucan",
        email: "applepear@example.com",
        bio: "Writing is not my strongest suit."
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postPhoto: ["Photo title can not be blank"]
  },
  session: {
    currentUser: {
      id: 57,
      username: "blue_hawk"
    }
  }
}
```

By default, no user is signed in. Thus session should return a null currentUser, and an empty array of errors.