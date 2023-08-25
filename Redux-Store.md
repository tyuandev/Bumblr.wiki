```js
store = {
  session: {
    currentUser: {
      userData,
      followers: [user_ids],
      following: [user_ids],
      likes: [post_Id],
      posts: [post_Id],
    },
  },
  users: {
    [ userId: {
      userData,
      followers: [user_id],
      posts: [posts_id],
    } ],
  },
  posts: {
    allPosts:[ {
      [postId]: {
        postData,
        notes: [notesId],
        likes,
      } ],
      optionalOrderedList: [],
    },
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
  },
};
```