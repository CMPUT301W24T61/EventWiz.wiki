## QR Code Event Check-In System Classes

## Class: Event

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store and manage event details such as name, date, and location | Organizer, Database |
| Generate unique QR codes for event check-in | QRCodeGenerator |
| Track and update attendance in real-time | Attendee |
| Optionally validate attendee location during check-in | GeolocationService |

---

## Class: Organizer

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Create events and manage their details | Event |
| Upload and manage event images/posters | ImageService |
| Communicate with attendees via push notifications | NotificationService |
| View and analyze attendance data | Dashboard |

---

## Class: Attendee

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Scan QR codes to check into events | QRCodeScanner |
| Manage personal profile information | ProfileService |
| Receive and view event notifications and details | NotificationService |

---

## Class: QRCodeGenerator

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Generate QR codes for events | Event |
| Provide QR codes for sharing with external services | Organizer |

---

## Class: QRCodeScanner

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
| Send targeted notifications to attendees | Organizer |
| Handle notification subscriptions and opt-outs | Attendee |

---

## Class: ImageService

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Upload and store images for events and profiles | Organizer, Attendee |
| Serve images to the app for display | Event |

---

## Class: ProfileService

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage attendee profiles | Attendee |
| Store and retrieve profile information | Database |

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
| Manage application-level settings and data | Database |
| Oversee user activity and content moderation | Organizer, Attendee |

---

## Class: Dashboard

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Display real-time attendance data | Event |
| Provide analytical insights to Organizers | Organizer |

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

