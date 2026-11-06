# **User/Profile**

### **UserActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-1c1bfabf-7fff-c9b5-fa83-7d12e74f4416"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborators
-- | --
Ask UserController to identify the user by their device ID | UserController
If the device has no profile, send the user to the profile screen to create one | ProfileActivity
Ask UserController which roles the user has | UserController
Display entrant-specific options when user has the entrant role | CampsiteSearchActivity, UserReservationActivity
Display campsite owner-specific options when user has the owner role | CampsiteOwnerActivity, OwnerReservationActivity
Display the administrator-specific options when user has the admin role | AdminActivity
Allow user to open the QR scanner | QRActivity
Allow user to navigate to their notifications | NotificationActivity
Allow user to navigate to their messages | MessageActivity
Allow user to navigate to their profile | ProfileActivity

</div></b>

### **ProfileActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-d5803596-7fff-a6bb-48d2-4cbbc070e472"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborators
-- | --
Display the user's name, email, phone number and profile image gotten from UserController | UserController, User
Allow the editing of these values and uploading/changing a profile image | Image
Display a button to open the app policy and guidelines | PolicyActivity
Validate edits and send confirmed changes to UserController |  
Allow the user to opt in or out of notifications and send the response to UserController |  
Allow the user to delete their profile |  

</div></b>

### **PolicyActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-bddde01a-7fff-d0b5-abbc-e991fc26a739"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborators
-- | --
Display the app policy and guidelines when opened from the profile screen | ProfileActivity
Display the campsite’s rules and cancellation policy | Campsite
Let the entrant confirm they have read the campsite rules and policies, and send that confirmation to the booking screen | BookingActivity

</div></b>

### **UserController**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f6b3c990-7fff-07c1-1b6f-65c94035c38f"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborators
-- | --
Identify the current user by looking up their device ID | DataBase
Create a new user profile the first time a device opens the app | User
Delete a profile including its profile image and waiting list entries | Image, LotteryController
Provide the list of all users to AdminController for browsing | AdminController
Validate profile changes and save the confirmed changes |  
Save the user’s notification preference |  
Check whether a user has a role and allow users to hold several roles |  

</div></b>

### **User**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b2a7f8a7-7fff-07ab-1546-3686a8d9182b"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborators
-- | --
Store the profile image reference | Image
Store whether notifications are turned on | NotificationController
Store the device ID that identifies the user |  
Store name, email and phone number |  
Store the set of roles (entrant, owner, admin) |  

</div></b>

# **Admin** 

### **AdminActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-a9b3faf6-7fff-f9a6-8f1c-6f339747765a"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborators
-- | --
Open only for users with the admin role, confirmed by AdminController | AdminController
Display lists of campsites, profiles and uploaded images to browse | Campsite, User, Image
Display the log of all notifications | Notification
Display the log of all messages between owners and entrants | Message
Allow admin to remove a registered campsite |  
Allow admin to remove a profile or a campsite owner that violates app policy |  
Allow admin to remove an uploaded image |  

</div></b>

### **AdminController**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-87ded269-7fff-48d4-d303-6f6d631460eb"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborators
-- | --
Ask UserController whether the current user is an admin | UserController
Get all campsites for browsing from CampsiteController | CampsiteController
Get all profiles for browsing from UserController | UserController
Get the log of all notifications | NotificationController
Get the log of all messages | MessageController
Remove campsites and profiles | DataBase
Get all uploaded images and be able to remove them | Image 

</div></b>

# **Campsites**

### **CampsiteSearchActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-73a98211-7fff-b315-6ae7-e49f27698d29"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Allow entrants to filter by date, location, and number of guests | DetailActivity
Allow entrants to search for campsites | Campsite
Display a list of Campsites based on the filters selected | CampsiteController
Allow entrants to select to optimum campsite |  
Display campsites summaries including name, location, maximum occupancy, and rating |  

### **DetailActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-1b3306e2-7fff-cc95-d7f6-3c034146c256"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display full details of the campsite including description, price, rules, and amenities | Campsite, CampsiteController
Display campsite location on map | Location
Display the campsite images, and ratings | Image
Display the available dates for the campsite | Availability
Allow entrant to give rating on the campsite | Rating
Allow entrant to join the lottery for an active campsite | LotteryController

</div></b>

### **QRActivity**

| Responsibilities | Collaborators |
|---|---|
| Allows entrants to scan the QR code | QRCode |
| Gets Campsite information from the scanned QR code | CampsiteController |
| Open the campsite details after scanning the QR code | DetailActivity |

### **CampsiteOwnerActivity**

| Responsibilities | Collaborators |
|---|---|
| Displays all the campsites that are registered by the owner | CampsiteController |
| Allow owners to select a campsite to view its information | DetailActivity |
| Allow owners to register a new campsite | CampsiteEditActivity |

### **CampsiteEditActivity**

| Responsibilities | Collaborators |
|---|---|
| Allow owners to edit campsite information such as name, description, maximum occupany, price, tags, and amenities | Campsite |
| Allow owners to register a new campsite | CampsiteController |
| Allow owners to set availability of a campsite and update it | Availability |
| Allow owners to set the campsite location | Location |
| Allow owners to upload campsite images | Image |
| Display the generated QR code for the owners campsite | QRCode |
| Allow owners to save campsite information | |

### **CampsiteController**

| Responsibilities | Collaborators |
|---|---|
| Get campsite information from firebase | Campsite, DataBase |
| Get the campsites registered by a specific owner | User |
| Generate a unique QR code for each campsite | QRCode |
| Gets the available dates for the campsite | Availability |
| Retrieve campsite ratings | Rating |
| Add new campsite to Firebase | |
| Update campsite information in Firebase | |
| Get a list of campsites based on search filters | |
| Retrieve campsite information from the generated QR code | |
| Save an entrant’s rating for a campsite | Rating |

### **Campsite**

| Responsibilities | Collaborators |
|---|---|
| Keeps the campsite’s geographical location | Location |
| Keeps the campsite’s available dates | Availability |
| Keeps the campsite’s ratings and images | Rating, Image |
| Keeps the campsite’s QR code, rules, and cancellation policy | QRCode |
| Keeps the campsite owner information | User |
| Keeps the campsite’s name, description, price, tags, maximum occupancy, and amenities | |

### **Availability**

| Responsibilities | Collaborators |
|---|---|
| Keeps the available dates of the campsite | Campsite |
| Check if a campsite is available at selected dates | ReservationController |
| Keeps the campsite dates that have already been booked | Reservation |

### **Rating**

| Responsibilities | Collaborators |
|---|---|
| Keep the rating given to a campsite by an entrant | User |
| Keep the campsite associated with the rating | Campsite |
| Keep the rating value | |

### **QRCode**

| Responsibilities | Collaborators |
|---|---|
| Keep the unique QR code associated with a campsite | Campsite |
| Provide campsite reference when scanned with the QR code | QRActivity |
| Keeps the campsite reference associated with the QR code | |

### **Location**

| Responsibilities | Collaborators |
|---|---|
| Keeps the location coordinates of a campsite | Campsite |
| Provide the campsite location to be displayed on a map | DetailActivity |

### **Image**

| Responsibilities | Collaborators |
|---|---|
| Keeps the information of images uploaded by campsite owners | Campsite |
| Keeps the information of profile images uploaded by profile owners | User |
| Keep the image’s storage firm | |
| Keeps the user associated with the image | |

# **Notifications/Messages**

### **NotificationActivity**

| Responsibilities | Collaborators |
|---|---|
| Display notification that are send to the user | NotificationController |
| Display notification about winning or losing the lottery | Notification |
| Display the notification of reservation whether they are cancelled or approved | |
| Allow campsite owners to view the notification they sent to the user | |
| Allow user to view their notifications details | |

### **NotificationController**

| Responsibilities | Collaborators |
|---|---|
| Create notification when entrants win or lose the lottery | LotteryController |
| Send reservation confirmation notification to the entrants | ReservationController |
| Allow owners of the campsite to send notification to the entrants on their lottery waiting list | WaitingListEntry |
| Check whether the user opted out of notification | User |
| Retrieve the notifications sent and received by the user | DataBase |
| Send the cancellation notification to the entrants | |
| Retrieve the log of notification for administrators | |

### **Notification**

| Responsibilities | Collaborators |
|---|---|
| Keep the notification message and the user receiving the message | User |
| Keep the notification status and the lottery or reservation associated with the notification | Lottery, Reservation |
| Keep the date and time the notification was sent | |
| Keep the user sending notification, if plausible | |

### **MessageActivity**

| Responsibilities | Collaborators |
|---|---|
| Allow campsite owners to send messages to the entrants about their campsite reservation | MessageController |
| Display messages about the campsite reservation | Message |
| Allow user to view their recieved messages | |

### **MessageController**

| Responsibilities | Collaborators |
|---|---|
| Send messages from campsite owners to entrants | Message, DataBase |
| Checks that the message is associated with the reservation | Reservation |
| Retrieve messages from firebase and message history for administrators: | |

### **Message**

| Responsibilities | Collaborators |
|---|---|
| Keeps the message content and the information of the campsite owner who is sending the message | User |
| Keep the date and time the message was sent and the reservation that is associated with the message | Reservation |
| Keeps the information of the entrants receiving the message | |

# **Lottery**

### **LotteryEditActivity**

| Responsibilities | Collaborators |
|---|---|
| Allow campsite owners to create a lottery for one or more campsites | LotteryController |
| Allow owners to set the registration period | Lottery |
| Allow owners to set the booking period for selected winners | |
| Allow owners to choose of lottery winners | |
| Allow owners to update their lottery information | |
| Allow owners to set an optional capacity for the waiting list | |

### **LotteryMonitorActivity**

| Responsibilities | Collaborators |
|---|---|
| Allow owners to monitor the progress of their lottery | LotteryController |
| Display the selected winners of the lottery | Lottery |
| Display the entrant who joined the lottery waiting list | WaitingListEntry |
| Display the reservation made by lottery winners | ReservationController |
| Display the lotteries created by the campsite owner | |
| Display the number of entrants participating in the lottery | |

### **LotteryController**

| Responsibilities | Collaborators |
|---|---|
| Create new lotteries for one or multiple campsites | Lottery, DataBase |
| Check if the lottery registration period is still active | Lottery |
| Add entrants to a lottery waiting list | WaitingListEntry |
| Pass the winners and losers to NotificationController | NotificationController |
| Update lottery information Firebase | |
| Remove entrants from a lottery waiting list | |
| Check if the waiting list has reached its maximum capacity | |
| Automatically selects the winners of the lottery after the registration period is over | |
| Update lottery results in Firebase | |
| Retrieve lottery information and results | |

### **Lottery**

| Responsibilities | Collaborators |
|---|---|
| Keep the information of campsite or campsites included in the lottery | Campsite |
| Keep the lottery status and the list of entrants participating in the lottery | WaitingListEntry |
| Keeps the lottery registration start and end times | |
| Keep the number of winners to be selected and the optional waiting list capacity | |
| Helps keeping the selected winners and lottery results | |
| Keep the booking period for selected winners | |

### **WaitingListEntry**

| Responsibilities | Collaborators |
|---|---|
| Helps keeping the information of the entrant who joined the waiting list | User |
| Keeps the lottery the entrants joined and the date the entrants joined the waiting list | Lottery |
| Keeps the entrants lottery results and the status of the entrants reservation opportunity | Reservation |

# **Reservations**

### **BookingActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-66da277f-7fff-76d4-96e8-6faf1633187d"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display the campsite in the lottery the entrant won | LotteryController
Display the dates still available for each campsite | ReservationController
Allow winner to enter number of guests | Reservation
Require entrant to confirm they read the campsite rules and policies before confirming | PolicyActivity
Allow winner to choose which campsite to reserve and which dates |  
Allow winner to reserve a reservation and send the request to ReservationController |  
Allow winner to decline a reservation and inform LotteryController |  

</div></b>

### **UserReservationActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0fd4b093-7fff-d2ec-c478-61edbdf1ac09"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display the entrant’s active and past reservations | ReservationController
Display the entrant’s cancelled or rejected reservations and their refund status | Reservation
Allow the cancelling of an active reservation |  
Offer a downloadable CSV of a confirmation or cancellation |  

</div></b>

### **OwnerReservationActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-4384718f-7fff-3189-1c8c-d04f216865f1"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display the active, past and cancelled reservations for the owner’s campsites | ReservationController
Allow the owner to reject a reservation | Reservation
Allow the owner to send a message to the entrant reserving their campsite | MessageActivity

</div></b>

### **ReservationController**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-320153ab-7fff-9bfa-477d-f0f4ced6f5c9"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Check that the entrant won the lottery and the booking period is open | LotteryController
Provide the available dates they can reserve the campsite for | Availability
Make sure rules and policies were confirmed before reserving | Reservation
Save the reservation and mark the dates as reserved | DataBase
Ask NotificationController to send confirmations, cancellations and rejections | NotificationController
Double-check the dates at booking time, then create the reservation |  
If an entrant cancels a reservation, set it to cancelled, free the dates and record the refund |  
If the owner rejects a reservation, set it to rejected, free the dates and record the refund |  
List all active, past and cancelled reservations for an entrant or an owner |  
Create the CSV file for a confirmation or cancellation |  

</div></b>

### **Reservation**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0c2baf17-7fff-0959-aae3-d32d4be60ad7"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Store entrant ID, campsite ID, dates, number of guests and price | User
Store reservation status | Availability
Store refund information for cancelled/rejected reservations | Campsite
Store booking details required for confirmation/cancellation | ReservationController 
Store whether the entrant confirmed the campsite rules and policies | 

</div></b>


# **DataBase**

### **DataBase**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-44c44297-7fff-c84b-3b4f-1bb8c21bbad0"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Create, read, update, delete and find users | User, UserController, AdminController
Create, read, update and delete campsites, availability and ratings | Campsite, Availability, Rating, CampsiteController
Create and update lotteries; add, update and remove waiting list entries; and store lottery results | Lottery, WaitingListEntry, LotteryController
Create, read and update reservations | Reservation, ReservationController
Store and read notifications and messages | Notification, Message, NotificationController, MessageController
Connect to Firebase Firestore | Firebase
Support real-time updates |  

</div></b>
