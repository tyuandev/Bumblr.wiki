Welcome to the Bumblr Feature List!

# Posts
* Any user should be able to view all posts. (GET /posts)
* Authorized users should be able to create a specific type of post (Text, Image, Quote). (POST /posts/new)
* Authorized users should be able to update their posts. (PUT /posts/:postId)
* Authorized users should be able to delete their posts. (DELETE /posts/:postId)

# Notes
* Any user should be able to view all notes on a post. (GET /posts/:postId/notes)
* Authorized users should be able to create a note on a post. (POST /posts/:postId/note/new)
* Authorized users should be able to update their note on a post. (PUT /notes/:noteId)
* Authorized users should be able to delete their note from a post. (DELETE /notes/:noteId)

# Likes
* Any user should be able to view the likes on a post. (GET /posts/:postId/likes)
* Authorized users should be able to like a post. (POST /posts/:postId/likes/new)
* Authorized users should be able to unlike a post. (DELETE /likes/:likeId)

# Follows
* Authorized users should be able to view who they follow. (GET /current/follows)
* Authorized users should be able to view who follows them. (GET /current/followers)
* Authorized users should be able to follow another user. (POST /current/follows/new)
* Authorized users should be able to unfollow another user. (DELETE /current/follows/:followId)