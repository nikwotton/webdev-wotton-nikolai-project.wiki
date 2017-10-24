Welcome to the webdev-wotton-nikolai-project wiki!

Problem:
Professors and students are often separated and students can find it difficult to see their professors as a regular person. This can introduce difficulty in utilizing office hours and otherwise interacting. 

Proposed Solution:
I want to create a website that allows students to make [harmless and school appropriate] memes of their professors and share them with each-other for a good laugh. Professors would be able to remove any memes they find inappropriate and view a collection of all memes they themselves are tagged with. Additionally, they can respond by putting up memes of their students. Students and teachers can up-vote or down-vote memes and there will be a leaderboard showing how teachers and students are fairing against each-other. 

Potential Domain Objects:
- Memes
- Un-captioned images
- Comments

Potential Human Users:
- Students
- Teachers
- Admin
- Anonymous

Goals:
- Students
  - Post memes of teachers
  - Comment on memes
  - up/down-vote memes
  - Remove their own post/comment/vote
  - upload/search un-captioned images
- Teachers
  - Post memes of students
  - Comment on memes
  - up/down-vote memes
  - Remove offensive memes/comments of themselves by anyone
  - upload/search un-captioned images
- Admins
  - See all memes/comments
  - Delete any meme/comment
  - Ban any user for inappropriate behavior
- Anonymous
  - View memes
  - View comments
  - Search memes by professor/student name

User Relations:
- Student-Teacher: students can mark teachers to follow
- Student-Teacher: Teachers can see memes posted of themselves
- Student-Student Student-Teacher and Teacher-Teacher: Everyone can comment/vote on each-other's posts

User-Object Relations:
- Both teachers and students have memes they've posted
- Both teachers and students have comments they've made
- Both teachers and students have memes posted of them

Object Relations:
- Memes link un-captioned images
- Memes have a list of comments
- Un-captioned images link all memes made using them