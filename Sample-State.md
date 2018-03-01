```javascript
{
  entities: {
    artists: {
      1: {
        id: 1,
        name: "The Flaming Lips",
        author_id: 11,
        likes: 12,
      },
      2: {
        id: 2,
        body: "mayhaps I will sleep for the winter",
        author_id: 25,
        likes: 16,
        current_user_likes: true
      }
    },
    albums: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "example.jp"
      }
    },
    tracks: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "example.jp"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    songUpload: ["Song audio cannot be blank"],
  },
  session: {
    id: 57,
    username: "bandman",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```