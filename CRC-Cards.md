# CRC Cards

---

## User

| Responsibilities | Collaborators |
|---|---|
| Store device ID and optional profile information (name, email, phone) | Profile |
| Store user role (entrant, organizer, admin) | Event, Admin |
| Store notification preference settings | Notification, Profile |
| Join or leave event waiting lists | WaitingList, Event |
| Respond to invitations | Invitation |

---

## Event

| Responsibilities | Collaborators |
|---|---|
| Store event name, description, time, place, price, and organizer | User |
| Store registration start and end time | WaitingList |
| Store event capacity and optional waiting list capacity limit | WaitingList, Enrollment |
| Store whether geolocation verification is required for joining | Location, WaitingList |
| Store optional promotional poster and QR-linked event details | EventImage, QRCode |
| Provide event overview/details for entrant and organizer views | QRCode, EventImage |
| Track event entrants, invited entrants, cancelled entrants, and enrolled attendees | WaitingList, Invitation, Enrollment |

---

## WaitingList

| Responsibilities | Collaborators |
|---|---|
| Add/remove users for a given event | User, Event |
| Maintain the current pool of entrants for an event | Event |
| Provide count of current entrants | Event |
| Enforce optional waiting list capacity limit when enabled | Event |
| Provide eligible entrant pool for lottery draw | Lottery |
| Validate whether join conditions are met (registration open, waiting list rules, geolocation rule if enabled) | Event, Location |
| Provide waiting list data for organizer list/dialog display | Event, Profile |

---

## Lottery

| Responsibilities | Collaborators |
|---|---|
| Randomly select a specified number of entrants from an event waiting list | Event, WaitingList |
| Draw replacement entrants when invitations are declined, cancelled, or expire | Invitation, WaitingList |
| Ensure selected entrants are unique and within event capacity | Event, Enrollment |
| Provide selection results for invitation creation | Invitation |
| Record lottery outcome for the event | Event |
| Provide lottery selection criteria/guidelines for entrant viewing | Event |

---

## Invitation

| Responsibilities | Collaborators |
|---|---|
| Link a selected entrant to an event invitation | User, Event |
| Track invitation status (pending, accepted, declined, expired, cancelled) | Event, User |
| Store invitation sent timestamp | Lottery |
| Store user response timestamp | User |
| Enforce invitation expiration rules | Event |
| Trigger replacement draw when an invitation is declined, cancelled, or expires | Lottery |
| Trigger notifications for selected entrants | Notification |

---

## Enrollment

| Responsibilities | Collaborators |
|---|---|
| Track confirmed registrations for an event | User, Event |
| Create enrollment after invitation acceptance | Invitation |
| Store enrollment timestamp | Invitation |
| Track cancelled entrants and removed participants | Event, User |
| Provide final enrolled attendee list for organizers | Event |
| Track attendance/check-in status updates | Event, User |
| Support cancellation by organizer or enrolled entrant | User, Event |
| Export final enrolled attendee list as CSV | Event |

---

## Notification

| Responsibilities | Collaborators |
|---|---|
| Create and send notifications related to lottery, invitation, and event actions | User, Event |
| Display a user's notification list | User, Profile |
| Notify entrants when they are chosen from the waiting list | Invitation, Lottery |
| Notify entrants when they are not chosen from the waiting list | Lottery |
| Support actionable invitation notifications (accept/decline) | Invitation |
| Support organizer broadcast messages to waiting list, selected, or cancelled entrant groups | Event, Enrollment, Admin |
| Store notification delivery status | User |
| Respect user notification preferences | Profile, User |
| Log notifications sent by organizers and the system | Admin |

---

## QRCode

| Responsibilities | Collaborators |
|---|---|
| Generate a unique promotional QR code for each event | Event |
| Store QR code payload / encoded event link | Event |
| Support opening event details from a scanned code | Event, User |
| Support joining an event waiting list from the QR-opened event details screen | Event, WaitingList |
| Validate QR code before opening event information | Event |
| Support QR code regeneration when needed | Event |

---

## EventImage

| Responsibilities | Collaborators |
|---|---|
| Store an optional promotional poster image for an event | Event |
| Support organizer upload of an event poster | Event, User |
| Support organizer update of an event poster | Event, User |
| Retrieve event poster for display on the event details page | Event |
| Support removal of inappropriate or obsolete event images | Admin, Event |
| Associate uploaded image with the correct event | Event |

---

## Location

| Responsibilities | Collaborators |
|---|---|
| Store device geolocation coordinates when a user joins an event waiting list | User, Event |
| Associate a recorded location with the relevant user and event | User, Event |
| Validate whether a user meets the event geolocation requirement when enabled | Event, WaitingList |
| Support organizer map visualization of where entrants joined from | Event |
| Respect enabled/disabled geolocation settings for each event | Event |
| Anonymize location data when appropriate | Admin |

---

## Profile

| Responsibilities | Collaborators |
|---|---|
| Display user profile information | User |
| Allow editing of personal details and contact information | User |
| Represent the device-identified entrant profile used without username/password login | User |
| Manage notification preferences | Notification |
| Show event history (joined waiting list, selected, not selected, enrolled, cancelled) | WaitingList, Invitation, Enrollment, Event |
| Support profile deletion | Admin, User |
| Support profile deletion confirmation flow | User |

---

## Admin

| Responsibilities | Collaborators |
|---|---|
| Browse events in the system | Event |
| Remove events that violate policy | Event |
| Browse entrant profiles in the system | Profile, User |
| Remove profiles when necessary | Profile, User |
| Browse uploaded event images | EventImage |
| Remove inappropriate event images | EventImage |
| Remove organizers that violate app policy | User, Event |
| Review logs of notifications sent to entrants | Notification |

---

## Event Filter

| Responsibilities | Collaborators |
|---|---|
| Filter events by interests or category | Event |
| Filter events by availability / registration status | Event |
| Filter events by date range | Event |
| Filter events by location | Event, Location |
| Provide event search functionality | Event |
| Support sorting of filtered event results | Event |

---

## FirebaseRepository

| Responsibilities | Collaborators |
|---|---|
| Persist and retrieve application data using Firebase | User, Event, WaitingList, Invitation, Enrollment |
| Store notification, image, QR code, and location records | Notification, EventImage, QRCode, Location |
| Support real-time updates for event and attendance/check-in data | Enrollment, Event |
| Provide a backend persistence boundary for the application | Admin |

