Welcome to the Bumblr Feature List!

# Posts
* Any user should be able to view all posts. (GET /posts)
* Authorized users should be able to create posts. (POST /posts/new)
* Authorized users should be able to update their posts. (PUT /posts/:postId)
* Authorized users should be able to delete their posts. (DELETE /posts/:postId)

# Comments
* Any user should be able to view all comments on a post. (GET /posts/:postId/comments)
* Authorized users should be able to create a comment on a post. (POST /posts/:postId/comments/new)
* Authorized users should be able to update their comment on a post. (PUT /comments/:commentId)
* Authorized users should be able to delete their comment from a post. (DELETE /comments/:commentId)

# Likes
* Any user should be able to view the likes on a post. (GET /posts/:postId/likes)
* Authorized users should be able to like a post. (POST /posts/:postId/likes/new)
* Authorized users should be able to unlike a post. (DELETE /likes/:likeId)

# Follows
* Authorized users should be able to view who they follow. (GET /current/follows)
* Authorized users should be able to view who follows them. (GET /current/followers)
* Authorized users should be able to follow another user. (POST /current/follows/new)
* Authorized users should be able to unfollow another user. (DELETE /current/follows/:followId)