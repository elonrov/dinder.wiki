### User and Session Auth 
* Each session will have multiple unique users, including 1 host that initiates the session and invites other users to join. 
* User accounts are not maintained on the backend, but will be validated on the frontend using userIds
* * Users will join by providing the shared sessionId and their unique userId
* SessionId expires after 1 hour and cannot be reaccessed 

### Options Generation
* Alpha version uses hardcoded array of 15 dinner option categories. 
* Once we can get the session functionality, we will use the Yelp API to generate a list of 15 options matching host-provided geo and price preferences.
 
### Option Profiles
* Restaurant profile details including photos, menu, reviews, description, location
* * details from Yelp API
* * On matching page, user can click into the option to review details before deciding whether to approve or reject.

### Matching & Winner Picking
* Upon login to session, each user will be provided each option to either approve or reject. 
* Upon all users completing their matching sessions, Dinder will either notify all users of the winning match, if there is one, or will auto-initiate a new round with a fresh batch of options if no option received 100% approval. 
* * An approval does not affect the options array; a rejection by any user removes that option from the master options array; if at the end of all matching sessions the array is of length 1- that option wins; if length is 0, new round is initiated; if length > 1, Dinder picks at random. 

## Bonus Features:
* Two rounds of the game: Round 1 to narrow down cuisine or neighborhood; Round 2 to pick a restaurant
* A 'superlike' and a 'veto'; 1 superlike can make up for 1 'no' vote, but not for a 'veto'. 
* Backend user auth for returning users
