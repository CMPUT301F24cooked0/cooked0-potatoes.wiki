# Administrator

| Responsibilities                                  | Collaborators |
|---------------------------------------------------|---------------|
| Store information about an administrator account  | Event         |
| Extends Role                                      | Role          |
| Browse events, profiles, and images               | Entrant       |
| Remove events, profiles, and images               | Organizer     |
| Invalidating QR codes                             | Facility      |
| Edit and remove facilities                        | QRCode        |

# Entrant

| Responsibilities                                                        | Collaborators       |
|-------------------------------------------------------------------------|---------------------|
| Provide, store, and update entrant information                          | Event               |
| Provide, update, and remove profile picture                             | QRCode              |
| Extends Role                                                            | User Pool           |
| Scan QRCodes to view event details and register                         | Role                |
| Cancel event registration                                               | Notification System |
| Accept and decline event invitations                                    | Administrator       |
| Auto-join and leave waitlists                                           |                     |
| Recieve and opt-out of notifications of event registration and statuses |                     |
| Geolocation storage                                                     |                     |
| Store and handle device id                                              |                     |

# Organizer

| Responsibilities                                                               | Collaborators       |
|--------------------------------------------------------------------------------|---------------------|
| Provide, store, and update organizer information                               | Event               |
| Provide, update, and remove profile picture                                    | Facility            |
| Create and manage facility profiles and its pictures                           | Administrator       |
| Upload and update event posters                                                | QRCode              |
| Extends Role                                                                   | User Pool           |
| Create and manage events                                                       | Role                |
| View and manage waitlists                                                      | Notification System |
| Monitor entrant participation, including geolocation verification              |                     |
| Set registration limit and event sampling rules                                |                     |
| Send notifications to entrants (event registration, cancellation, withdrawals) |                     |
| Draw replacement entrants, if cancellations occur                              |                     |
| View final list of confirmed participants                                      |                     |

# Event

| Responsibilities                                      | Collaborators |
|-------------------------------------------------------|---------------|
| Store event details (name, date, time, capacity)      | Organizer     |
| Store event poster image                              | Facility      |
| Allow organizers to update information                | QRCode        |
| Manage notification of registration status            | Administrator |
| Geolocation verification                              | User Pool     |
| Interface with QRCode for event registration          |               |
| Work with User Pool to handle registration processes  |               |

# Role

| Responsibilities                                     | Collaborators |
|------------------------------------------------------|---------------|
| Initialize and store preliminary profile information | Entrants      |
| Initialize role privileges and actions               | Organizers    |
| Create and manage facility profiles and its pictures | Administrator |

# QRCode

| Responsibilities                                                 | Collaborators |
|------------------------------------------------------------------|---------------|
| Generate and store unique QR Codes for events in the database    | Entrant       |
| Use the camera                                                   | Organizer     |
| Scan and recognize QR Codes for event details and registration   | Event         |
| Verify entrant registration status to display correct event view | Administrator |

# User Pool

| Responsibilities                                                           | Collaborators       |
|----------------------------------------------------------------------------|---------------------|
| Manage waitlists for events                                                | Entrant             |
| Randomly select a specific number of registered entrants for participation | Organizer           |
| Handle cancellations, declination, withdrawals and draw replacements       | Event               |
| Track entrant registration status (selected, waitlist, declined, etc.)     | Administrator       |
| Handle entrant status updates from selections in notifications             | Notification System |

# Facility

| Responsibilities                                         | Collaborators |
|----------------------------------------------------------|---------------|
| Store and update facility information (name and address) | Organizer     |
| Allow organizers to create and manage facility profiles  | Event         |
| Store and update facility profile images                 | Entrant       |

# Notification System

| Responsibilities                            | Collaborators |
|---------------------------------------------|---------------|
| Send notifications to entrants              | Event         |
| Handle opt-out preferences for entrants     | Entrant       |
| Track entrants who opt-out of notifications | Organizer     |
| Handle entrant selections in notifications  | User Pool     |
|                                             | Administrator |