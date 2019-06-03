```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        photoURL: "/url",
        authorId: 11,
        dateCreated: 2018-04-23T18:25:43.511Z
        caption: "posting this for the gram!"
        commentIds: [25],
        likerIds: [25],
      },
      2: {
        id: 2,
        photoURL: "/url",
        authorId: 25,
        dateCreated: 2018-04-24T18:25:43.511Z
        caption: "also posting this for the gram!"
        commentIds: [11],
        likerIds: [11],
      },
      3: {
        id: 3,
        photoURL: "/url",
        authorId: 11,
        dateCreated: 2018-04-25T18:25:43.511Z
        caption: "posting this for the gram again!"
        commentIds: [11],
        likerIds: [25],
      }
    },
    users: {
      11: {
        id: 11,
        username: "instagrammer1",
        authoredphotoIds: [1, 3], 
        followerIds: [],
        followingIds: []       
      },
      25: {
        id: 25,
        username: "instagrammer2",
        authoredphotoIds: [2],
        followerIds: [],
        followingIds: [] 
      }
    },
    photoLikes: { // change this up?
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
                body: "here is a comment",
         commenterId: 11,
             photoId: 1,
             likerId: []
            },
                 11: {
               body: "here is another comment",
        commenterId: 25,
            photoId: 1,
            likerId: []
            },
                 12: {
               body: "i love comments",
        commenterId: 25,
            photoId: 3,
            likerId: [] 
            },
    }
/*worry about stories later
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
    },*/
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