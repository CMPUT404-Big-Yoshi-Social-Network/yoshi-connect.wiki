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
    - [ ] Storyboard rough draft (Designated to: Alinn)
    - [ ] UML (Designated to: Kezziah) 
    - [ ] Clarification on User Stories (Designated to: Tommy) 

# ????

## Agenda 
- [ ] UML Discussion (Kezziah)
- [ ] Update on Storyboards / Interface design (Alinn)
- [ ] Did we get clarification on the User Stories? (Tommy / Allan)
- [ ] Discussing initialization of code base 
- [ ] Update on Groups 
- [ ] Follow-up on questions 
- [ ] Split up the User Stories for P1

## Notes 
- Reminder: Application architecture
    - NodeJS (Backend) 
        - Express.js
    - MongoDB (Database) 
    - ReactJS w/ Bootstrap (Frontend) 

## Next week