# Inviter screen
This is the screen where the inviter can invite guests.
## Input parameters
* Number of cars
* Estimated arrival time
## Output parameters
* Past invites
## Actions
* Create an invitation based on input parameters
* Modify an invitation overriding the current input parameters
* UI - Consider animation

# Guard screen
This is the screen where the guard is handling the invitations and guests.
## Input parameters
* Search terms
## Output parameters
* List of invitations sorted by probability
## Actions
* Increase number of entered cars/Decrease number of invited yet to come
* Undo last action
* Shift start (in case of logged out guard)
* Shift end (In case of logged in guard)

# Moderator screen
This is the screen where the moderator can download the event log and configure the active guards.
## Input parameters
* Search for a user to promote/demote
## Output parameters
* User list according to search
## Actions
* Promote user
* Demote user
* Download report