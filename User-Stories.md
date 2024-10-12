# User Stories

User needs are expressed in the form of partial user stories:

As a , I want .

These descriptions may change to correct omissions and clarify noticed issues. New requirements will be introduced for the final project part.

**All user stories follow the format `US <user_id>.<type_id>.<story_id> | SP <story_points> | RE <risk_estimate> | HWCP <done_by_halfway_checkpoint_Y_N> | <story>`**

Where story points are in the integer range [1, 5] and risk estimate is in the integer range [1, 3].

User ID 1 is for entrants in the lottery system, user ID 2 is for organizers, and user ID 3 is for administrators.

## User

US 01.01.01 | SP 1 | RE 1 | HWCP N | As an entrant, I want to join the waiting list for a specific event

US 01.01.02 | SP 1 | RE 1 | HWCP N | As an entrant, I want to leave the waiting list for a specific event

US 01.02.01 | SP 1 | RE 1 | HWCP Y | As an entrant, I want to provide my personal information such as name, email, and optional phone number in the app

US 01.02.02 | SP 1 | RE 1 | HWCP Y | As an entrant, I want to update information such as name, email, and contact information on my profile

US 01.03.01 | SP 2 | RE 2 | HWCP Y | As an entrant, I want to upload a profile picture for a more personalized experience

US 01.03.02 | SP 1 | RE 1 | HWCP Y | As an entrant, I want to remove my profile picture if need be

US 01.03.03 | SP 3 | RE 2 | HWCP Y | As an entrant, I want my profile picture to be deterministically generated from my profile name if I haven't uploaded a profile image yet

US 01.04.01 | SP 3 | RE 3 | HWCP N | As an entrant, I want to receive a notification when chosen from the waiting list (when I "win" the lottery)

US 01.04.02 | SP 3 | RE 3 | HWCP N | As an entrant, I want to receive a notification of not being chosen on the app (when I "lose" the lottery)

US 01.04.03 | SP 4 | RE 2 | HWCP N | As an entrant, I want to opt out of receiving notifications from organizers and admin

US 01.05.01 | SP 1 | RE 1 | HWCP Y | As an entrant, I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up

US 01.05.02 | SP 1 | RE 1 | HWCP Y | As an entrant, I want to be able to accept the invitation to register/sign up when chosen to participate in an event

US 01.05.03 | SP 1 | RE 1 | HWCP Y | As an entrant, I want to be able to decline an invitation when chosen to participate in an event

US 01.06.01 | SP 4 | RE 2 | HWCP N | As an entrant, I want to view event details within the app by scanning the promotional QR code

US 01.06.02 | SP 4 | RE 2 | HWCP N | As an entrant, I want to be able to sign up for an event by scanning the QR code

US 01.07.01 | SP 3 | RE 3 | HWCP Y | As an entrant, I want to be identified by my device, so that I don't have to use a username and password

US 01.08.01 | SP 2 | RE 2 | HWCP N | As an entrant, I want to be warned before joining a waiting list that requires geolocation.

## Organizer

US 02.01.01 | SP 5 | RE 3 | HWCP N | As an organizer, I want to create a new event and generate a unique promotional QR code that links to the event description and event poster in the app

US 02.01.02 | SP 1 | RE 1 | HWCP N | As an organizer, I want to store hash data of the generated QR code in my database

US 02.01.03 | SP 4 | RE 2 | HWCP Y | As an organizer, I want to create and manage my facility profile

US 02.02.01 | SP 1 | RE 1 | HWCP Y | As an organizer, I want to view the list of entrants who joined my event waiting list

US 02.02.02 | SP 5 | RE 3 | HWCP N | As an organizer, I want to see on a map where entrants joined my event waiting list from

US 02.02.03 | SP 2 | RE 2 | HWCP N | As an organizer, I want to enable or disable the geolocation requirement for my event.

US 02.03.01 | SP 1 | RE 1 | HWCP Y | As an organizer, I want to OPTIONALLY limit the number of entrants who can join my waiting list

US 02.04.01 | SP 2 | RE 2 | HWCP Y | As an organizer, I want to upload an event poster to provide visual information to entrants

US 02.04.02 | SP 2 | RE 2 | HWCP Y | As an organizer, I want to update an event poster to provide visual information to entrants

US 02.05.01 | SP 3 | RE 3 | HWCP N | As an organizer, I want to send a notification to chosen entrants to sign up for events

US 02.05.02 | SP 1 | RE 1 | HWCP Y | As an organizer, I want to set the system to sample a specified number of attendees to register for the event

US 02.05.03 | SP 1 | RE 1 | HWCP Y | As an organizer, I want to be able to draw a replacement applicant from the pooling system when a previously selected applicant cancels or rejects the invitation

US 02.06.01 | SP 1 | RE 1 | HWCP Y | As an organizer, I want to view a list of all chosen entrants who are invited to apply

US 02.06.02 | SP 1 | RE 1 | HWCP Y | As an organizer, I want to see a list of all the cancelled entrants

US 02.06.03 | SP 1 | RE 1 | HWCP Y | As an organizer, I want to see a final list of entrants who enrolled for the event

US 02.06.04 | SP 2 | RE 1 | HWCP Y | As an organizer, I want to cancel entrants who did not sign up for the event

US 02.07.01 | SP 3 | RE 3 | HWCP N | As an organizer, I want to send notifications to all entrants on the waiting list

US 02.07.02 | SP 3 | RE 3 | HWCP N | As an organizer, I want to send notifications to all selected entrants

US 02.07.03 | SP 3 | RE 3 | HWCP N | As an organizer, I want to send a notification to all cancelled entrants

## Admin

US 03.01.01 | SP 2 | RE 1 | HWCP Y | As an administrator, I want to be able to remove events

US 03.02.01 | SP 2 | RE 1 | HWCP Y | As an administrator, I want to be able to remove profiles

US 03.03.01 | SP 2 | RE 1 | HWCP Y | As an administrator, I want to be able to remove images

US 03.03.02 | SP 2 | RE 1 | HWCP N | As an administrator, I want to be able to remove hashed QR code data

US 03.04.01 | SP 1 | RE 1 | HWCP Y | As an administrator, I want to be able to browse events

US 03.05.01 | SP 1 | RE 1 | HWCP Y | As an administrator, I want to be able to browse profiles

US 03.06.01 | SP 1 | RE 2 | HWCP Y | As an administrator, I want to be able to browse images

US 03.07.01 | SP 3 | RE 2 | HWCP Y | As an administrator, I want to remove facilities that violate app policy
