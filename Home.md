# Architecture/Block Diagram
![Block Diagram](https://github.com/suryarawat/DigitalDeck/blob/feature/documentation/Architecture.svg)
## Class Diagram
![Class Diagram](https://github.com/suryarawat/DigitalDeck/blob/feature/documentation/class%20diagram%202.png)
<br/>

***

<br/>

# Meetings
## Meeting 1
| Date | Duration |
| --- | --- |
|30 January 2022 | 1.5 hours|

- Create user stories up to 3 to be discussed in the meeting with TA

- Idea discussion:
  - Bookmark manager
  - AirBnB for Cars
  - E-Comm platform
  - E-comm platform with specialty items(shoes)
  - Travel destination Guide for Children
  - Digital Card Deck(playing cards)
  - Wordle(game) implementation with slightly different features
- Mostly preferring to select Digital card deck but let’s keep e-comm as back-up idea. 
- User story discussion rough draft:
  1. The game should automatically shuffle the deck for me
  2. The game should be able to randomly distribute the card 
  3. I should be able to see who won and how many cards the player have in possession at any point in game
  4. I should be able to create and join multiplayer lobbies 

- Decide the project name: let’s not do this for now
- Decided to set up a meeting with TA between 2-5PM during the week
- Hold on finalizing the project name until we talk with TA
- Discussion on commit standards
- Next Steps:
  - Schedule a meeting after TA meeting to create tasks, decide on technologies to use.
  - Assign tasks and get started.

## Meeting 2 - TA session
| Date | Duration |
| --- | --- |
|02 February 2022 | 0.5 hours|
- user stories provided by the TA:
  1. As a user I would like to pause the game and resume in another place. For example, leave the game and come back to keep going.
- Discuss if the ideas are core features or user stories.
- How detailed do we have to be in the block diagram. More details still needed.
- Added TA to repo.

## Meeting 3
| Date | Duration |
| --- | --- |
|05 February 2022 | 1 hours|
- Started with finalizing team/project name.
- Decided to use Vue.js.
- Created the user stories for Sprint 1.
- Worked on proposal.


## Meeting 4
| Date | Duration |
| --- | --- |
|18 February 2022 | 1.5 hours|
- Vue js installation party.
- Added a template UI to repo.
- Issue prioritization discussion.
- Next meeting scheduled for Nodejs and MongoDB installation party.


## Meeting 5
| Date | Duration |
| --- | --- |
|19 February 2022 | 1 hours|
- Created basic backend for the project.


## Meeting 6
| Date | Duration |
| --- | --- |
|29 February 2022 | .5 hours|
- Discussed the progress on issues.
- Decided on when to finish the remaining issues so that we have time to do CI/CD.
- Assigned admin tasks like updating architecture diagram, Jenkins.


## Meeting 7
| Date | Duration |
| --- | --- |
|12 March 2022 | 1.5 hours|
- Discussed issues for sprint 3
- Discussed the requirements for sprint 3 such as testing, features etc.
- Decided on what socket library to use from socekt.io and colyseus(github opensource).


## Meeting 8
| Date | Duration |
| --- | --- |
|13 March 2022 | 1 hours|
- Created and assigned issues to each team member.
- Socket.io installation and basic implementation go through session.


## Meeting 9
| Date | Duration |
| --- | --- |
|02 April 2022 | 0.5 hours|
- Status updates on issues
- Discussed the plan for the final sprint submission.


<br/>

***

<br/>

# Test Plan
[**Testing plan document**](https://docs.google.com/document/d/1gn1RSuIi9rvI_rYqd09ncLMFHYQhox0N/edit?usp=sharing&ouid=108605978937246848596&rtpof=true&sd=true) covers the following sections:
  - Change Log
  - Scope
  - Roles & Responsibilities 
  - Test Levels
  - Test Completeness
  - Testing Tools
  - Test Environment

<br/>

***

<br/>

# Standards

## Code & commit standards
  - Every feature/ticket should have it's own feature branch formatted as ```DD-#issue-num-ticketname```
  - Upon completion the features should be merged with a dev branch with at least 1 approval on PR
  - Test dev branch, if everything works push(PR) to main
  - The main branch should have automatic deployment CI/CD
  - Code should follow CamelCase naming convention and follow Object Oriented Design.

<br/>

***

<br/>

# Technologies
**Vue.js:**

* The frontend will be handled by Vue.js with a little bit of **CSS** and **JavaScript** for draggable divs and other effects.
 
**Node.js:**

* Node.js is one of the first choices to handle backend logic for Vue.js, so that is what we will be using as well.
 
**Express.js:** 

* To manage HTTP requests, routing and other server related logic we will be using Express.js. It is also standard server framework for Node.js
 
**MongoDB:** 

* The above technologies are easily integrated with MongoDB. So, this will be our first choice too.

