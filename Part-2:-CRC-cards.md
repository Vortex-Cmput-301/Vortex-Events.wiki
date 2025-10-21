### Class: sessionManager
| Responsibility | Collaborator |
|----------------|---------------|
| - show login screen  <br> - get credentials from user  <br> - show login button  <br> - pass credentials to user manager  <br> - get corresponding profile based on credentials  <br> - passes user to mainMenu | - mainMenu  <br> - users/organizers/admin |

---

### Class: mainMenu
| Responsibility | Collaborator |
|----------------|---------------|
| - shows welcome message  <br> - contains navigation bar  <br> - contains profile  <br> - shows user events  <br> - notification | - Navigation bar  <br> - session manager  <br> - user/organizers/admin |

---

### Class: notificationMenu
| Responsibility | Collaborator |
|----------------|---------------|
| - displays all of current user/organizers/admin notifications | - Navigation bar  <br> - users/admin/organizers |

---

### Class: navigationBar
| Responsibility | Collaborator |
|----------------|---------------|
| - contains QR icon, create events icon (organizer), explore events, notificationsMenu  <br> - shows navigation-bar  <br> - directs user to correct fragment based on clicked icon | - search  <br> - explorePage  <br> - qrScanner  <br> - profileSettings  <br> - user/admin/organizer |

---

### Class: search
| Responsibility | Collaborator |
|----------------|---------------|
| - shows searchBar  <br> - get input from user  <br> - filter events based on user input  <br> - show results | - explorePage  <br> - events |

---

### Class: events
| Responsibility | Collaborator |
|----------------|---------------|
| - contains event attributes (description, location, poster’s name, tags, place, time, poster, description, waiting list limit, waiting list)  <br> - show events page for specific events  <br> - shows back button | - explorePage  <br> - users/admin/organizers |

---

### Class: explorePage
| Responsibility | Collaborator |
|----------------|---------------|
| - holds events  <br> - shows events based on preference, location, trending events  <br> - contains searchBar  <br> - shows results based on searchBar  <br> - shows back button | - events  <br> - searchBar  <br> - users/admin/organizers  <br> - profileSettings |

---

### Class: qrScanner
| Responsibility | Collaborator |
|----------------|---------------|
| - activates camera  <br> - successful QR scan leads to specific events page  <br> - shows back button | - navigationBar  <br> - events  <br> - users/admin/organizers |

---

### Class: profileSettings
| Responsibility | Collaborator |
|----------------|---------------|
| - allows users/admin/organizer to change attributes  <br> - contains attributes such as billing info, location, login info, notification settings  <br> - passes notification settings into notificationMenu  <br> - passes location to explorePage | - users/admin/organizers  <br> - notificationMenu  <br> - explorePage |

---

### Class: user
| Responsibility | Collaborator |
|----------------|---------------|
| - enrolls in events  <br> - accepts/declines invitations  <br> - contains profile settings  <br> - search for events | - profileSettings  <br> - qrScanner  <br> - explorePage  <br> - events  <br> - navigationBar  <br> - notificationMenu  <br> - mainMenu  <br> - sessionManager |

---

### Class: organizers
| Responsibility | Collaborator |
|----------------|---------------|
| - makes events  <br> - sends out invitations  <br> - set event details  <br> - view users in lottery  <br> - view accepted users | - profileSettings  <br> - qrScanner  <br> - explorePage  <br> - events  <br> - navigationBar  <br> - notificationMenu  <br> - mainMenu  <br> - sessionManager |

---

### Class: admin
| Responsibility | Collaborator |
|----------------|---------------|
| - oversee events  <br> - has access to everything  <br> - can manually remove events, users, and organizers as they see fit | - profileSettings  <br> - qrScanner  <br> - explorePage  <br> - events  <br> - navigationBar  <br> - notificationMenu  <br> - mainMenu  <br> - sessionManager |
