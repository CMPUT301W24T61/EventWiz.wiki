## QR Code Event Check-In System Classes

## Class: Organizer

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Create events | Event |
| Generate unique QR codes | QRCodeGenerator |
| Reuse existing QR codes | Attendee |
| View list of attendees | GeolocationService |
| Send notifications to attendees|NotificationService|
| Upload event posters|ImageService|
| Track real-time attendance|AttendanceTracker|
| Share QR code images to other apps|
| Generate promotion QR codes|SignUpLimitChecker (optional)|
| View map of check-ins|MapService|
| View attendee sign-ups|
| Limit the number of attendees (optional)|

---

## Class: Attendee

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Scan QR codes to check into events | QRCodeScanner |
| Update profile information | ProfileService |
| Receive push notifications | NotificationService |
| View event details and announcements|EventDashBoard|
| Generate profile picture from profile name||
| Upload profile pictures|ImageService|
| Remove profile pictures|
| Sign up for events|SignUpManager|
| Browse Events|EventRepository|
| View signed-up events

---

## Class: Event

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage event details|Organizer|
| Store attendee list|Attendee|
| Store attendance|Administrator|
| Send notifications to attendees|NotificationService|
| Carry event posters|EventPosterUploader|
| Store unique QR check-in/promotional codes|QRCodeGenerator|
| Reuse QR codes

---

## Class: QRCodeGenerator

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Generate QR check-in & promotional codes for events | Event |
| Provide QR codes for sharing with external services | Organizer |


---

## Class: QRCodeScannerActivity

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Scan QR codes using the device's camera | Attendee |
| Validate QR code data against event details | Event |

---

## Class: FirebaseService

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Handle data storage and retrieval in Firebase | Event, Organizer, Attendee |
| Manage real-time data synchronization | Event |

---

## Class: NotificationService

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Send notifications to attendees | Organizer |
| Receive push notifications to be sent | Attendee |

---

## Class: ImageService

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Upload and store images for event posters and profiles | Organizer, Attendee |
| Serve images to the app for display | Event |
| Enlarge Image Thumbnail on Click||


---

## Class: ProfileService

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage attendee profiles | Attendee |
| Store and retrieve profile information | FireBaseService |

---

## Class: GeolocationService

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Verify attendee location during event check-in | Attendee |
| Provide location data to the Organizer for analytics | Organizer |

---

## Class: Administrator

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage application-level settings and data | FireBaseService |
| Oversee user activity and content moderation | Organizer, Attendee |

---

## Class: EventDashboard

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Display real-time attendance data | Event |
| Provide checked-in/signed up attendee Counts | Organizer |


---

## Class: EventRepository

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Abstract the data layer for event operations | FirebaseService |

---

## Class: UserRepository

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Abstract the data layer for user operations | FirebaseService |

---

## Class: ImageRepository

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Abstract the data layer for image operations | FirebaseService, ImageService |

---

## Class: NotificationRepository

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Abstract the data layer for notification operations | FirebaseService, NotificationService |

---
## Class: AttendanceTracker

| Responsibilities | Collaborators |
| ---------------- | ------------- |
|Track real-time attendance|Organizer|
|                          |Event|
|                          |Attendee|

## Class: BrowseEventsActivity

| Responsiblities | Collaborators |
| --------------- | ------------- |
| Display information for events | Event |





