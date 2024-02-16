## QR Code Event Check-In System Classes

### Class: `Event`
| Attribute | Type | Description |
|-----------|------|-------------|
| id | String | Unique identifier for the event |
| title | String | Name of the event |
| date | DateTime | When the event is scheduled |
| location | String | Physical location of the event |
| qrCode | String | QR code data for the event |
| attendeeLimit | Integer | Maximum number of attendees (optional) |
| attendees | List<Attendee> | List of attendees who checked in |

| Responsibilities | Collaborators |
|------------------|---------------|
| Manage event details | Organizer, FirebaseService |
| Generate QR codes | QRCodeService |
| Track attendance | Attendee |
| Validate check-ins | GeolocationService, QRCodeScanner |

| Methods | Return Type | Description |
|---------|-------------|-------------|
| createEvent() | void | Sets up a new event with details |
| generateQRCode() | void | Creates a unique QR code for the event |
| checkInAttendee() | void | Registers an attendee's check-in |
| sendUpdate() | void | Sends a notification with event updates |

### Class: `Organizer`
| Attribute | Type | Description |
|-----------|------|-------------|
| id | String | Unique identifier for the organizer |
| name | String | Name of the organizer |
| events | List<Event> | Events organized by this person |

| Responsibilities | Collaborators |
|------------------|---------------|
| Create and update events | Event |
| Upload event images | ImageService |
| Send notifications | NotificationService |

| Methods | Return Type | Description |
|---------|-------------|-------------|
| createEvent() | Event | Creates a new event |
| updateEvent() | void | Updates details for an existing event |
| sendNotification() | void | Sends out a notification to attendees |

### Class: `Attendee`
| Attribute | Type | Description |
|-----------|------|-------------|
| id | String | Unique identifier for the attendee |
| name | String | Name of the attendee |
| profileImage | Image | Profile picture of the attendee |
| checkedInEvents | List<Event> | Events the attendee has checked into |

| Responsibilities | Collaborators |
|------------------|---------------|
| Check into events | Event, QRCodeScanner |
| Manage personal profile | ProfileService |
| Receive event updates | NotificationService |

| Methods | Return Type | Description |
|---------|-------------|-------------|
| checkIn() | void | Checks the attendee into an event |
| updateProfile() | void | Updates the attendee's profile information |
| receiveNotification() | void | Receives a notification from the organizer |