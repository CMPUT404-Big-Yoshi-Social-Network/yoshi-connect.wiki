# 01/11/2022

## Agenda 

- [x] Discuss project description 
    - [ ] Add description of Yoshi Connect to repo -- Assigned to Kezziah 
- [x] Standup 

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
- [ ] Decide our two groups we coordinate with (Designated to: Omar) 
- [ ] Finish outlining user stories (expectations, etc.) (Designated to: Tommy) 
- [ ] Rough draft of surface level designs (Designated to: Alinn; Note: Ref. to Omar to see example site)
   - Ideally: Color Scheme, Storyboard rough draft
   - Share posts in the website to other websites (Optional feature)
- [ ] UML (Rough) (Designated to: Kezziah)
- [ ] Add description to GitHub (Designated to: Kezziah) 
- [x] Decide a website name 
- [ ] Deciding frameworks (Designated to: Alinn) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Omar) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Tommy) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Allan) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Kezziah) -- Search up and list out the pros and cons and what you prefer

# 01/18/2022

## Agenda 

- [] Discuss frameworks + choose frameworks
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
- [ ] Decide our two groups we coordinate with (Designated to: Omar) 
- [ ] Finish outlining user stories (expectations, etc.) (Designated to: Tommy) 
- [ ] Rough draft of surface level designs (Designated to: Alinn; Note: Ref. to Omar to see example site)
   - Ideally: Color Scheme, Storyboard rough draft
   - Share posts in the website to other websites (Optional feature)
- [ ] UML (Rough) (Designated to: Kezziah)
- [ ] Add description to GitHub (Designated to: Kezziah) 
- [x] Decide a website name 
- [ ] Deciding frameworks (Designated to: Alinn) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Omar) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Tommy) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Allan) -- Search up and list out the pros and cons and what you prefer
- [ ] Deciding frameworks (Designated to: Kezziah) -- Search up and list out the pros and cons and what you prefer