```js
store = {
  session: {
    currentUser: {
      userData,
    },
  },
  users: {
    allUsers: [ userId: {
      userData,
      posts: [
        postsData: {
          likes,
          notes
        },
      ]
    } ],
    singleUser: {
      userData,
      follows: [user_ids],
      likes: [posts: [
        postData: {
          likes,
          notes
      }]],
      following: [user_ids],
      posts : [posts]
    }
  },
  posts: {
    allPosts:[
      [postId]: {
        postData,
        notes: [notesId],
        likes,
      } ],
      optionalOrderedList: [],
    },
  notes: {
    allNotes: {
      [notesId]: {
        notesData,
        post_Id,
        user_Id,
      },
    },
    optionalOrderedList: [],
  }
}
```