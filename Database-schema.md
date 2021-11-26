## Tables
* Users - All possible actors in the system.
* Invitations - The active and inactive current invitations.
* Event log - Aggregation of events conducted by the different parties in the system.
### Users
#### Primary key - user_id.
* user_id - Identification for a specific user (UUID).
* first_name - User's first name
* last_name - User's last name
* level - Permission level for the user.
  * Basic - Regular users.
  * Guard - Security guards operating the gate.
  * Moderators - Security moderators reponsible for the total security and the gatekeeping.
* cellular_number - User's cellular phone number (Should be restricted with Regex)
* email - User's email address (Should be restricted with Regex).
### Invitations
#### Primary key - invitation_id.
* invitation_id - Identification for an active or inactive current invitation (UUID).
* user_id - The identification of the summoning user.
* invitees_admited - Number of guests already passed the gate.
* invitees_amount - Number of total invited guests.
* invitees_arrival_time - The time and date when the guests are arriving.
* active- The status of the request.
* creation_time - When was this entry created.
* mod_time - When was the last action performed on this entry.
* comment - Some free text for the guard, limited to a reasonable amount of characters.
### Event log
#### Primary key - event_id.
* event_it - Identification for a past event.
* event_time - Time stamp of the event.
* event_type - Classification of the event occured, could be one of the following:
  * Invitation creation - The user created an invitation.
  * Invitation modification - The user modified the invitation.
  * Guest entered - The guard actively approved a guest.
  * Guest cancelled - The guard fixes a mistake of wrongly indicated entry.
  * Guard shift start - The guard started a shift.
  * Guard shift end - The guard ended a shift.
* amount_before - (Optional) Amount of X before the event (For example 5 guests invited).
* amount_after - (Optional) Amount of X after the event (For example 4 guests remaining).
* summoner - (Optional) Who's invitation is this? - Correlates to the User's UUID.
* guard_id - The identification of the guard performed the action.
* invitation_id - (Optional) The identification of the invite in question.

