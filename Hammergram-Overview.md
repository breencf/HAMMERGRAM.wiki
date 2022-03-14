# Hammergram

#### Hammergram is a Napa/Sonoma themed Instagram clone for sharing bottle shots of your overpriced, overextracted, and over-oaked California wines, designed for mobile phones. Do most people need this? No. But do you need this, you who balled out on some Screaming Eagle? Yes, yes you do. #unicornzzzzz

## Features

### Posts
Table:
(id (PK):int, image:string, location:decimal(nullable), caption:VC255(nullable), createdAt:timestamp)
 MVP
* Users can create/post photos of their hammers to Hammergram.
* Users can delete pposts
* Posts will be viewable on their profile page in a grid format, and they are shared to the feeds of other users who follow the poster.
* Users can add a caption and location to their post that is editable, but the photo itself is not editable once posted.
Stretch
* Location is tied to Google Places API
* Global/Popular feed similar to Instagram's explore page
* Indexable/searchable hashtages
* Multiple photo posts with swipethrough

### Likes
Table:
(id (PK):int, userId:int, postId:int(nullable), commentId:int(nullable)) 
MVP
* Users can like posts. The number of likes a post has is rendered with the post itself.
* Users can like comments. The number of likes a comment has is rendered underneath the comment.
* Users can rescind their likes (unlike).
Stretch
* Double tap/click to like/unlike

### Comments
Table:
(id (PK):int, userId:int, postId:int(nullable), caption:VC255, commentId:int(nullable)*) * is for stretch
MVP
* Users can comment on posts. Comments render underneath the post.
* Users can delete their comments.
* Users cannot edit their comments
Stretch
* Users can comment on/reply to other comments, and it is rendered to reflect it is a response

### Follows
Table:
(id (PK):int, user1Id:int, user2Id:int (both fkeys and u1 != u2))
MVP
* Users can follow other users
* Users can view who other users follow, and counts are rendered on profile
* Users can view who other users are followed by, and counts are rendered on profile

### Stretch Features (roughly in order of priority)
* Desktop Mediaquery
* Search and Hashtags
* AWS upload
* DMs with Websocket
* Infinite Scroll
* Live camera upload from Mobile phone
* Stories



