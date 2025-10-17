# Plan of action for UI mock-ups

| Screen name | Relevant user stories | Basic criteria | number |
| :------- | :------: | -------: | -------: |
| Login/Sign up screen | US 01.02.01, US 01.07.01 | - Text field for email and password (password should be hidden) <br> - Login/Register buttons <br> - Should be smaller button or link type of text for people who don't want to create an account/ sign in | 1 |  
| Main menu | US 01.01.02, US 01.02.03, US 01.01.03, US 01.01.04 | - Should have a welcome <br> - Bottom menu bar with buttons that go to the explore page, QR code page, create event and search <br> - Icons should NOT be emojis but rather actual icons from an icon marketplace like fontawesome.com <br> - Small icon for notifications at the top that should lead to the notification page <br> - Should display a feed of events the user has signed up for/created or a "You have no events" with a button leading to the explore page right under the message if the user has none | 2 |  
| Explore page | US 01.01.03, US 01.01.04 | - List of trending events <br> - Should be a drop down menu above the feed for how the events are sorted and filtered <br> - The different filters can be selected according to your judgment  <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 3 |  
| Search results | US 01.01.03, US 01.01.04 | - Search bar should be at the top <br> - Add filters and sorting drop down menus <br> - If user hasn't searched anything centre of the screen should say "Search something", if there's no results it should say "No events found" or otherwise show a list of events that pertain to the search <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 4 |  
| Event details | US 01.01.02, US 01.05.04, US 01.05.05, US 01.06.02 | - All the information the user can access for the event should be present on this screen <br> - Whoever makes this screen should make the event creation screen too for the sake of consistency <br>  - There should be a bunch of fields that's up to your judgment (also work with the CRC cards guys to see what info an event class might need) <br> - Should be a back button on a top corner <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in)| 5 |  
| Event sign up page | US 01.01.01 | - All sign up field should be present. The fields needed are up to your judgment this is just a lockup <br> - Should have a cancel and delete button <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 6 |  
| Notifications screen | US 01.04.01, US 01.04.02, US 01.04.03 | - Notification toggle in the top corner <br> - List of notifications (check relevant user stories for examples) <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 7 |  
| Profile page |  | - Should be able to access the account settings tab and registered events and created events tabs here <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 8 |  
| Account settings | US 01.02.02, US 01.02.04,  | - Should display name, email, and password but keep it hidden <br> - Log out button (Might have to make a second mockup that displays the confirm log out) <br> - Should be a big red delete account button | 9 |  
| Confirm account delete splash screen | US 01.02.04 | - Makes the user type the word delete to ensure they are sure about their decision | 9.5 |  
| Confirm attendance screen | US 01.05.01, US 01.05.02, US 01.05.03 | - Should be accessible from notification screen <br> - Accept or decline button and congrats screen <br> - Decline button should have a splash screen asking if they're sure | 10 |  
| Create event screen | US 02.01.01, US 02.01.04, US 02.02.03, US 02.03.01, US 02.04.01 | - Should look like the sign up events screen but has fields the organizer would fill in <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 11 |  
| Event details (Organizer view) | US 02.02.01, US 02.02.02, US 02.05.01 , US 02.05.02, US 02.05.03 | - Should look like the event create page but should be relevant to the user stories associated <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 12 |  
| Edit event screen | US 02.01.01, US 02.01.04, US 02.02.03, US 02.03.01, US 02.04.01, US 02.04.02, US 02.05.03,  | - Should look the event create screen but some fields cant be changed and with the relevant style changes <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 13 |  
| Enrolled members | US 02.05.02, US 02.05.03, US 02.06.01, US 02.06.02, US 02.06.03, US 02.06.04, US 02.06.05, US 02.07.01, US 02.07.02, US 02.07.03 | - Should be accessible from the event details screen <br> - Should display a list of confirmed members and let the organizer know if people declined invitations <br> - Export to CSV button should be present somewhere in the top corner <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in)| 15 |  
| QR code scan | US 01.06.01,  | - Background should be the device camera with a square corner outlines to line up the camera with the code <br> - Exit button in a top corner <br> - Successful scan redirects you to the event page unsuccessful one pops up a toast message that says it failed/invalid <br> - The bottom bar from the menu bar should persist (let the person who did the main menu screen copy-paste it in) | 16 |  


[suggested color codes](https://coolors.co/3b87f7-ea33f7-122de9)


# Suggested workload:
  * **Person 1:** 1, 5, 11, 12
  * **Person 2:** 2, 6, 15
  * **Person 3:** 3, 7, 10, 16
  * **Person 4:** 4, 8, 9, 9.5

# Suggested Design Principles and Conventions:
  * Each person that finishes a mock-up presents it to the group before pushing it to github
  * We try to re-use icons whenever we can
  * I've found the eventbrite app to be a nice inspiration