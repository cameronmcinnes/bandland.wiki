```javascript
{
  entities: {
    bands: {
      1: {
        id: 1,
        name: "The Flaming Lips",
        follows: 12,
      },
      2: {
        id: 2,
        name: "Rad Lads",
        follows: 16,
      }
    },
    albums: {
      15: {
        id: 15,
        username: "Yoshimi Battles the Pink Robots",
        cover_img_url: "example.jp",
        artist_id: 1
      }
    },
    tracks: {
      11: {
        id: 11,
        title: "Do You Realize",
        ord: 1,
        album_id: 15
      }
    }
    fans: {
      27: {
        id: 27,
        username: "bandman",
        img_url: "profile.jpg"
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