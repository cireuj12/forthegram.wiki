```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        photoURL: "/url",
        authorId: 11,
      },
      2: {
        id: 2,
        photoURL: "/url",
        authorId: 25,
      },
      3: {
        id: 3,
        photoURL: "/url",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "instagrammer1",
        authoredphotoIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "instagrammer2",
        authoredphotoIds: [2],
        photoURL: "/url"
      }
    },
    photoLikes: {
      10: {
        likerId: 11,
        photoId: 1,
      },
      11: {
        likerId: 25,
        photoId: 1,
      },
      12: {
        likerId: 25,
        photoId: 3,
      },
    }
    photoComments: {
                  10: {
         commenterId: 11,
             photoId: 1,
            },
                 11: {
        commenterId: 25,
            photoId: 1,
            },
                 12: {
        commenterId: 25,
            photoId: 3,
            },
    }
    stories: {
        1: {
           id: 1,
           storyURL: "/url",
           authorId: 11,
        },
        2: {
           id: 2,
           storyURL: "/url",
           authorId: 25,
        },
        3: {
           id: 3,
           storyURL: "/url",
           authorId: 11,
        }
    },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment cannot be blank"],
  },
  session: { currentUserId: 23 }
}





```