## Author
- makes posts
- makes friends
- befriends other authors
- likes posts
- comments on posts
- a generally nice person
## Server Admin
- manages a node
- allows people to sign up
- responsible for private data :(
## Follow
- friend another author and they accept the friend request
- they will send their posts to your inbox
## Friend
- someone who follows you.
## True Friend
- bidirectional friendship.
## Real Friend
- true friend
## Server
- a host that hosts authors and vouches for them
## Restful service
- the model of the service and its API
## UI
- the HTML/CSS/JS coated version user interface
## Public Post
- this is a post that will show up publicly.
- it has a public URL
- anyone can see it
- public posts can be liked
- public posts can have comments from friends
## Friend Post
- this is a post that is shared to friends (followers)
- since it is sent, it is a message and not changeable
- friend posts can be liked
- friend posts can have comments sent back to the author via the author’s inbox
## Inbox
- this is what a READER or USER of the social network has. They make friends, and friends send objects to their inbox
- this forms the backbone of the timeline of the social media user
- this receives likes and comments
## Remote
- A node to node connection. Requests from another node. HTTP Basic Auth authenticated
## Local
- a local user accessing the REST API. Likely will use their cookie-auth, basic auth, or token auth. Local usually implies you check whether or not the user should have access. For instance local API access to the inbox should be limited to only that authenticated authors—don’t snoop!