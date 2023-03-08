# 01/11/2022

## Agenda 

- [x] Discuss project description 
    - [x] Add description of Yoshi Connect to repo -- Assigned to Kezziah 

## Notes 

### Basic outline of Project Description 

Expectations: 
- Allow the importing of other sources of posts (GitHub, Twitter, etc.) 
- Allow distributed sharing of posts and content 
- Author sitting on one server can aggregate the posts of their friends on other servers 
- Inbox model 
    - Share posts to friends by sending them your posts 
        - Similar to [Activity Pub](https://www.w3.org/TR/activitypub/)
- Encryption and security is “secondary” to keep project simple and restful 

Design: 
- For you page (ref. Old YouTube, TikTok, Reddit) 
- Layers: Public (Everyone), Friends, DMs
- Focus: Inbox "Homepage" -- Subscribed 

Need: 
- Two other groups to work this
    - We have: Matt's group, who else? -- Assigned to Omar to find

User Stories: 
- Node specification

Scenario: 
- Log into SocialDistribution (Yoshi Connect)
- See stream filled with posts that arrived in my inbox 
- Browse the new posts and click like on anything by friend Steph (another node) 
- When I click like, node sends a like object to Steph’s inbox that references her post
- Then I comment on Steph’s post 
- It sends a comment object to Steph’s inbox that references her post 
- Steph’s node will process events at her inbox and record the comments and likes appropriately 
- I write a public post, a PSA about how PSA are pretentious and performative social media and shouldn’t make them 
- I make an unlisted image post containing an image for the PSA and reference it from my PSA post 
- My node records my post and makes a URL for both posts and proceeds to send my public post to the inboxes of everyone who follows me 
- My node knows who follows me and can send public posts to each of those inboxes 
    - Might have a scaling problem in the future 
- I write a message to Steph, a post private to just her 
- This post is sent to her inbox 
- Steph logs into her node and sees her stream and my public post 
- She also sees that I’ve liked and commented her post 

Scenario Summary: 
- All actions from authors are routed through the inbox of the receiving authors by the node itself 
- Nodes will store copies of posts because they receive them in the inbox 
- Likes, Comments, Public Posts, Friends Only Posts, Private Posts, are all sent to the inbox of the author 

## Next week 
- [x] Finish outlining user stories (expectations, etc.) (Designated to: Tommy) 
- [x] UML (Rough) (Designated to: Kezziah)
- [x] Add description to GitHub (Designated to: Kezziah) 
- [x] Decide a website name 
- [x] Deciding frameworks (Designated to: Alinn) -- Search up and list out the pros and cons and what you prefer
- [x] Deciding frameworks (Designated to: Omar) -- Search up and list out the pros and cons and what you prefer
- [x] Deciding frameworks (Designated to: Tommy) -- Search up and list out the pros and cons and what you prefer
- [x] Deciding frameworks (Designated to: Allan) -- Search up and list out the pros and cons and what you prefer
- [x] Deciding frameworks (Designated to: Kezziah) -- Search up and list out the pros and cons and what you prefer

# 01/18/2022

## Agenda 
- [x] Discuss frameworks + choose frameworks (Everyone)
- [x] Verify User Stories specs are drafted (Tommy)
- [x] Update on design progress (Alinn)
- [x] Discuss UML (Kezziah)
- [x] Assign milestones (Tommy)

## Notes 
- Made a new section: Storyboard, UML, and Frontend spec on wiki
- Should we have a backend section so we all stay on the same page? 

### Suggested frameworks and why
- I suggest: ReactJS (Frontend) with Bootstrap, NodeJS / Heroku (Backend) 
    - Why: I have worked loosely with ReactJS Bootstrap and NodeJS; can work with Heroku too (no preference here) 
        - React is super popular and as beginners, I think there is a lot of resources we can rely on; Bootstrap also has a lot of nice frontend aspects 
        - NodeJS is known to be very good with React (Both frontend and backend libraries use the same JavaScript language); not sure if we will go through this in class or not?
        - Heroku is good and Heroku has simple interface; also I think we go over it in-class
        - I (Omar) have some experience with deploying NodeJS on Heroku as well because of my Discord bot.
- **Final choice:**
    - NodeJS (Backend) 
        - Express.js
    - MongoDB (Database) 
    - ReactJS w/ Bootstrap (Frontend) 
- No light mode, only dark mode 

## Next week 
- Refine UML (Designated to: Kezziah) 
   - [x] Separate ServerAdmin and Server
   - [x] Combine post responsibilities on Author
   - [x] Have consistent identity remove on Author 
   - [x] Stream note on Author 
   - [x] Other authors cannot modify other authors' posts is for Server
   - [x] Create a Profile object coupled with Author 
   - [x] Remove Google thing in Author
- Rough draft of surface level designs (Designated to: Alinn; Note: Ref. to Omar to see example site)
   - Ideally: 
       - [x] Color Scheme
- [x] Decide our two groups we coordinate with (Designated to: Omar) 
- [x] List the unsure User Stories to be posted for clarification on eClass (Designated to: Tommy) 
    - [x] Allan posts eClass post about User Stories

# 01/25/2022

## Agenda 
- [x] UML Discussion (Kezziah)
- [x] Update on Storyboards / Interface design (Alinn)
- [x] Did we get clarification on the User Stories? (Tommy / Allan)
- [x] Did we find another team to couple with? (Omar)

## Notes 
- Reminder: Application architecture
    - NodeJS (Backend) 
        - Express.js
    - MongoDB (Database) 
    - ReactJS w/ Bootstrap (Frontend) 
- Two Groups: Matt and Leen

## Next week
    - [x] Storyboard rough draft (Designated to: Alinn)
    - [x] UML (Designated to: Kezziah) 
    - [x] Clarification on User Stories (Designated to: Tommy) 

# 02/01/2023

## Agenda 
- [x] UML Discussion (Kezziah)
- [x] Update on Storyboards / Interface design (Alinn)
- [x] Did we get clarification on the User Stories? (Tommy / Allan)
- [x] Discussing initialization of code base 
- [x] Update on Groups 
- [x] Split up the User Stories for P1
- [x] Get Repo Links for Teams Working with and add to Wiki

## Notes 
- Reminder: Application architecture
    - NodeJS (Backend) 
        - Express.js
    - MongoDB (Database) 
    - ReactJS w/ Bootstrap (Frontend) 
- Project 1 Tasks:
    - 0	As an author I want to make public posts.
    - 1	As an author I want to edit public posts.
    - 2	As an author, posts I create can link to images.
    - 3	As an author, posts I create can be images.
    - 4	As a server admin, images can be hosted on my server.
    - 5	As an author, posts I create can be private to another author.
    - 6	As an author, posts I create can be private to my friends.
    - 9	As an author, posts I make can be in simple plain text.
    - 10 As an author, posts I make can be in CommonMark.
    - 12 As a server admin, I want to host multiple authors on my server.
    - 14 As an author, I want to pull in my GitHub activity to my “stream”.
    - 15 As an author, I want to post posts to my “stream”.
    - 16 As an author, I want to delete my own public posts.
    - 17 As an author, I want to befriend local authors.
    - 19 As an author, I want to feel safe about sharing images and posts with my friends – images shared to friends should only be visible to friends. [public images are public]
    - 20 As an author, when someone sends me a friends only-post I want to see the likes.
    - 22* As an author, I want un-befriend local authors.
    - 23 As an author, I want to be able to use my web-browser to manage my profile.
    - 24 As an author, I want to be able to use my web-browser to manage/author my posts.
    - 25 As a server admin, I want to be able add, modify, and remove authors.
    - 27 As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
    - 28 As a server admin, I want a restful interface for most operations.
    - 29 As an author, other authors cannot modify my public post.
    - 32 As an author, I want to like posts that I can access.
    - 33 As an author, my server will know about my friends.
    - 34 As an author, When I befriend someone (they accept my friend request) I follow them, only when the other author befriends me do I count as a real friend – a bi-directional follow is a true friend.
    - 34 As an author, I want to know if I have friend requests.
    - 35 As an author I should be able to browse the public posts of everyone.

## Next week
- Slides to add: (Designated to: Alinn) 
    - [x] Add Sign Up
    - [x] Comment section (w/ image on the left side and text only above the comments) 
    - [x] Follow requests same tab as notifications (only the 10 most recent notifications): comments, likes, follows)
    - [x] Slide when viewing as a friend
    - [x] Search slide
- [x] NodeJS Setup (Designated to: Kezziah) 
- [x] MongoDB Setup (Designated to: Tommy) 
- [x] React Setup (Designated to: Allan / Omar) 
- [x] Heroku Setup (Designated to: Omar)
- [x] Get Repos add to Wiki (Designated to: Kezziah) 

# 02/08/2023

## Agenda 
- [x] Pick 10/30 User Stories to do for the week (split by two)
- [x] Storyboard Updates and Upload

## Notes
- Deadline for Project 1: Mar 3, 2023

- Prior to tasks: [admin page](https://docs.adminjs.co/installation/plugins/express), friends / followers
- Project 1 Tasks:
    - **Week 1**:
    - Create server admin page 
    - 12 As a server admin, I want to host multiple authors on my server.
    - 25 As a server admin, I want to be able add, modify, and remove authors.
    - 27 As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
    - 28 As a server admin, I want a restful interface for most operations.
    - 4	As a server admin, images can be hosted on my server.

    - 34 As an author, When I befriend someone (they accept my friend request) I follow them, only when the other author befriends me do I count as a real friend – a bi-directional follow is a true friend.

    - 0	As an author I want to make public posts.
    - 1	As an author I want to edit public posts.

    - 2	As an author, posts I create can link to images.
    - 3	As an author, posts I create can be images.

    - **Next Week**:
    - 5	As an author, posts I create can be private to another author.
    - 6	As an author, posts I create can be private to my friends.
    - 9	As an author, posts I make can be in simple plain text.
    - 10 As an author, posts I make can be in CommonMark.
    - 14 As an author, I want to pull in my GitHub activity to my “stream”.
    - 15 As an author, I want to post posts to my “stream”.
    - 16 As an author, I want to delete my own public posts.
    - 17 As an author, I want to befriend local authors.
    - 19 As an author, I want to feel safe about sharing images and posts with my friends – images shared to friends should only be visible to friends. [public images are public]
    - 20 As an author, when someone sends me a friends only-post I want to see the likes.
    - 22* As an author, I want un-befriend local authors.
    - 23 As an author, I want to be able to use my web-browser to manage my profile.
    - 24 As an author, I want to be able to use my web-browser to manage/author my posts.
    - 29 As an author, other authors cannot modify my public post.
    - 32 As an author, I want to like posts that I can access.
    - 33 As an author, my server will know about my friends.
    - 34 As an author, I want to know if I have friend requests.
    - 35 As an author I should be able to browse the public posts of everyone.

## Next Week
- Tasks for Tommy and KC 
    - [x] Create server admin page 
    - [x] Create authors and save them in database (Login / Sign Up) 
    - [x] 12 As a server admin, I want to host multiple authors on my server.
    - [ ] 25 As a server admin, I want to be able add, modify, and remove authors.
    - [x] 27 As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
    - [x] 28 As a server admin, I want a restful interface for most operations
    - [ ] 4	As a server admin, images can be hosted on my server.
- Tasks for Alinn
    - [ ] 34 As an author, When I befriend someone (they accept my friend request) I follow them, only when the other author befriends me do I count as a real friend – a bi-directional follow is a true friend.
    - [ ] Unit Testing
- Tasks for Omar 
    - [ ] 0	As an author I want to make public posts.
    - [ ] 1	As an author I want to edit public posts.
- Tasks for Allan 
    - [ ] 2	As an author, posts I create can link to images.
    - [ ] 3	As an author, posts I create can be images.
- [x] Heroku Accounts (Designated to: Alinn (done), Kezziah (done)) 
- [x] Add MongoDB (Designated to: Alinn (done), Kezziah (done), Omar (done), Allan (done))
- [x] Get clarification on recent discussion (Designated to: Kezziah) 
- Slides To Make (Designated to: Alinn)
    - [x] Sign Up slide: Add username, remove sign-up with only username and password (no other options like using Google) 
        - [ ] After pressing OK -> (Background: Public Feed) Presenting pop-up: Prompt to add friends -> Press Next -> Add activity (e.g., GitHub) -> Press Finish
    - [x] Settings 
    - [x] Remove "Title" for posts in profile slide 
    - [] Viewing your own profile slide 
    - [x] Note about the Yoshi Connect button on top-left corner (where it clicks to) -- goes to the main page (public feed)
    - [x] Friend Feed (Friends list on the left-side -> white instead of green)
        - [x] Add a slide should the user clicking a friend in Friends List and going to Friend Profile
    - [ ] Outsourced posts slides ("embedded for videos")
    - [ ] Post view w/ text box and specifying text type (refer to User Stories and UML)
    - [x] Add about me in profile
    - [x] Slide when viewing as a follower
    - [ ] Review the post User Stories to update the specs in the post making slide 
    - [ ] Add an image limit error message slide
    - [ ] Sharing profile slide
    - [x] Search section to be on top bar; remove from right-tab 
    - [ ] Make notes on the left and right bar 
    - [x] Dropdown notifications on the top bar and remove from right-side bar 
- [ ] Storyboards Uploaded (Designated to: Alinn)

# 02/15/2023

## Agenda 
- [x] Pick 20/30 User Stories to do for the week (split by two)
- [x] Mark Completed User Stories in Project
- [x] Storyboard Updates and Upload
- [x] Demo what has been completed 
- [x] Handling Frontend assign
- [x] Handling Unit Tests assign 
- [x] Assign smaller issues in admin-setup PR

## Notes
- Deadline for Project 1: Mar 3, 2023

- Project 1 Tasks:
    - Tommy: 
        - 25 As a server admin, I want to be able add, modify, and remove authors.
        - 4	As a server admin, images can be hosted on my server.
    - Kezziah
        - 34 As an author, When I befriend someone (they accept my friend request) I follow them, only when the other author befriends me do I count as a real friend – a bi-directional follow is a true friend.
        - 17 As an author, I want to befriend local authors.
        - 22* As an author, I want un-befriend local authors.
        - 34 As an author, I want to know if I have friend requests.
        - 33 As an author, my server will know about my friends.
        - 19 As an author, I want to feel safe about sharing images and posts with my friends – images shared to friends should only be visible to friends. [public images are public]
    - Allan / Tommy
        - 0	As an author I want to make public posts.
        - 1	As an author I want to edit public posts.
        - 2	As an author, posts I create can link to images.
        - 3	As an author, posts I create can be images.
        - 9	As an author, posts I make can be in simple plain text.
        - 16 As an author, I want to delete my own public posts.
        - 15 As an author, I want to post posts to my “stream”.
        - 29 As an author, other authors cannot modify my public post.
        - 32 As an author, I want to like posts that I can access.
    - Omar / Alinn 
        - Frontend / Unit Testing

    - **Upcoming Weeks**:
    - 35 As an author I should be able to browse the public posts of everyone.
    - 10 As an author, posts I make can be in CommonMark.
    - 14 As an author, I want to pull in my GitHub activity to my “stream”.
    - 5	As an author, posts I create can be private to another author.
    - 6	As an author, posts I create can be private to my friends.
    - 20 As an author, when someone sends me a friends only-post I want to see the likes.
    - 23 As an author, I want to be able to use my web-browser to manage my profile.
    - 24 As an author, I want to be able to use my web-browser to manage/author my posts.

## Next Week
- Immediate storyboards uploaded to Wiki (Designated to: Alinn)
- Complete user stories for the week

# 02/27/2023

## Agenda 
- Split remaining User Stories 
- Check what we have completed 

## Notes
- Deadline for Project 1: Mar 3, 2023

- Project 1 Tasks:
    - Tommy: 
        - 25 As a server admin, I want to be able add, modify, and remove authors.
        - 4	As a server admin, images can be hosted on my server.
    - Kezziah
        - 22* As an author, I want un-befriend local authors.
        - 19 As an author, I want to feel safe about sharing images and posts with my friends – images shared to friends should only be visible to friends. [public images are public]
    - Allan / Tommy
        - 2	As an author, posts I create can link to images.
        - 3	As an author, posts I create can be images.
        - 15 As an author, I want to post posts to my “stream”.
        - 32 As an author, I want to like posts that I can access.
        - Swagger.io
        - 10 As an author, posts I make can be in CommonMark.
        - 5	As an author, posts I create can be private to another author.
        - 6	As an author, posts I create can be private to my friends.
        - 35 As an author I should be able to browse the public posts of everyone.
        - 20 As an author, when someone sends me a friends only-post I want to see the likes.
    - Omar / Alinn 
        - Frontend / Unit Testing
        - 24 As an author, I want to be able to use my web-browser to manage/author my posts.
        - 23 As an author, I want to be able to use my web-browser to manage my profile.

## Next Week
- Complete user stories for the week

# 03/8/2023

## Agenda 
- Review TA feedback
- Backend Refactor and Migration 
- Frontend improvements 
- Testing Implications (Backend / Frontend) 

## Notes
- Testing (*Make sure that the response to a request is sending back the correct status) 
    - Backend: 
        - Trying to send request (follow) to itself (Author)
        - Requesting image / post that does not exist 
        - Checking authentication (Admin / Regular) 
    - Frontend: 
        - Checking buttons appear or disappear based on state
        - No scroll bars in unnecessary places 
        - Error pages sent when needed 
        - Upload image even if cancel post 
        - Deleting post is deleted in database (not accessible anymore on Frontend
    - Backend / Frontend: JS Injection 
- Documentation 
    - openAPI requires more details and consistency in descriptions 
        - Add examples 
    - Style Guide for coding conventions and documentation conventions 
- Frontend Refactor (UI)
    - Add system statuses when necessary 
    - Stop flickering when switching between pages 
    - Stop requirement to refresh to see change 
    - Simplify components (sharing components, remove redundancies) 
    - Welcome -> Public Feed (Not logged in) UI
- Frontend Refactor (Request) 
    - Axios refactor from ```req.body.data``` to ```req.body```
    - Add activate and deactivate functionality and have it as a REQUIREMENT before the signed up user can access YoshiConnect
    - Welcome -> Public Feed (Not logged in) functionality
- Backend Refactor 
    - Migrate endpoints
    - Update URLs
    - Connect ot Frontend
- User Stories
    1. #37: Access to unlisted posts 
    2. #24, #10, #14: Sharing functionality
    3. #16: CommonMark
    4. #8: Image Links (Clarify) 
    5. #12
- Storyboard
    - Add a storyboard replacing the Welcome screen with the Public Feed (not logged in) 
    - Adding animations and depth to the User Interface
- Backend / Frontend: 
    - Cutting down requests 
## Next Week
- Testing in Notes (Designated to: Allan) 
- Documentation in Notes (Designated to: Alinn) 
- Frontend Refactor (UI) (Designated to: Omar / Alinn) 
- Frontend Refactor (Request) (Designated to: Kezziah)
- Backend Refactor (Designated to: Kezziah / Tommy) 
- User Stories: 1, 2, 5 (Designated to: Kezziah) 
- User Stories: 3 (Designated to: Tommy) 
- User Stories: 4 (Designated to: Allan) 
- Backend / Frontend (Designated to: Tommy / Kezziah) 