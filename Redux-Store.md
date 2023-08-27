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
      posts: [posts_id],
    } ],
    singleUser: {
      userData,
      follows,
      likes,
      following,
      posts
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