# CRC Cards

---

## User

| Responsibilities | Collaborators |
|---|---|
| Store device ID + basic profile info (name/email/phone optional) | |
| Store role (entrant / organizer / admin) | Event |
| Store notification opt-in/out | WaitingList, Invitation |

---

## Event

| Responsibilities | Collaborators |
|---|---|
| Store event details + registration open/close + capacity | User |
| Link to organizer | WaitingList, Lottery |
| Expose event details page (what QR opens) | Invitation, Enrollment, QRCode |

---

## Waitinglist

| Responsibilities | Collaborators |
|---|---|
| Add/remove users for a given event | Event |
| Provide count of entrants | User |
| Provide eligible pool for lottery draw | Lottery |

---

## Lottery

| Responsibilities | Collaborators |
|---|---|
| Draw N winners from WaitingList when registration closes | Event |
| Draw replacement when someone declines/cancels | WaitingList |
| Ensure no duplicates + respect capacity | Invitation, Enrollment |

---

## Invitation

| Responsibilities | Collaborators |
|---|---|
| Link selected user to event after lottery | User |
| Track invitation status (pending/accepted/declined/expired) | Event |
| Store timestamp of invitation sent | Lottery |
| Store timestamp of user responses | |
| Handle invitation expiration logic | |
| Trigger replacement draw on decline/expire | Notification |

---

## Enrollment

| Responsibilities | Collaborators |
|---|---|
| Track confirmed registrations for event | User |
| Store enrollement timestamp | Event |
| Link user to event after acceptance | Invitation |
| Provide final attendee list | |
| Track attendance status | |
| Support cancellation by organizer/user | |

---

## Notification

| Responsibilities | Collaborators |
|---|---|
| Send notifications to users based on events | User |
| Track notification type (won/lost/selected/cancelled/general) | Event |
| Store notification delivery status | Lottery |
| Respect user opt-out preferences | Invitation |
| Log all notifications sent | |
| Support bulk notification to user groups | |
| Handle organization broadcast messages | Admin |

---

## QRCode

| Responsibilities | Collaborators |
|---|---|
| General unique QR code for each event | Event |
| Store QR code data/payload | |
| Link QR code to event detail page | |
| Support scanning via device camera | |
| Validate QR code authentically | |
| Handle QR code generation | |

---

## Images

| Responsibilities | Collaborators |
|---|---|
| Generate unique QR code for each event | Event |
| Store QR code data/payload | |
| Link QR code to event detail page | |
| Support scanning via device camera | |
| Validate QR code authenticity | |
| Handle QR code regeneration | |

---

## Location

| Responsibilities | Collaborators |
|---|---|
| Store geological coordinates when joining waitlist | User |
| Associate location with user and event | Event |
| Support map visualizations for organizers | WaitingList |
| Respect opt-out/disable settings per event | |
| Anonymize location data | |
| Validate location accuracy | |

---

## Profile

| Responsibilities | Collaborators |
|---|---|
| Display user information screen | User |
| Allow editing of personal details | Event |
| Show event history (won/lost/enrolled) | Enrollement |
| Support profile deletion | |
| Manage notification preferences | |
| Display device ID identifier | |

---

## Admin

| Responsibilities | Collaborators |
|---|---|
| Browse and remove events | Event |
| Browse and remove profiles | User |
| Browse and remove images | Image |
| Remove organizers violating policy | |
| Review notification logs | Notifications |
| Access system wide stats | |
| Manage reported content | |

---

## Event Filter

| Responsibilities | Collaborators |
|---|---|
| Filter events by interests | Event |
| Filter events by availability | |
| Filter events by date range | |
| Filter events by location | |
| Provide search functionality | |
| Support sorting options | |

