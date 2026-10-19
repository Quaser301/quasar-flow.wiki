# **User/Profile**

### **UserActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-73a98211-7fff-b315-6ae7-e49f27698d29"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilites | Collaborator
-- | --
Ask UserController to identify the user by their device ID | UserController
Display all options based on the user’s role | CampsiteSearchActivity, OwnerCampsiteActivity, AdminActivity
Allow the user to open the QR scanner and navigate to their notifications and profile | QRActivity, NotificationActivity, ProfileActivity

</div><br /></b>


</div><br /></b>



# **Campsites**
### **SearchActivity**
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-73a98211-7fff-b315-6ae7-e49f27698d29"><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Allow entrants to filter by date, location, and number of guests | DetailActivity
Allow entrants to search for campsites | Campsite
Display a list of Campsites based on the filters selected | CampsiteController
Allow entrants to select to optimum campsite |  
Display campsites summaries including name, location, maximum occupancy, and rating |  



### **detailActivity**

| Responsibilities | Collaborators |
|---|---|
| Display full details of the campsite including description, price, rules, and amenities | Campsite, CampsiteController |
| Display campsite location on map | Location |
| Display the campsite images and ratings | Image, Rating |
| Display the available dates for the campsite | Availability |
| Allow entrant to give rating on the campsite | Rating |
| Allow entrant to join the lottery for an active campsite | LotteryController |

### **qrActivity**

| Responsibilities | Collaborators |
|---|---|
| Allow entrants to scan a campsite QR code | QRCode |
| Get campsite information from the scanned QR code | campsiteController |
| Open the campsite details after scanning the QR code | detailActivity |

### **ownerListActivity**

| Responsibilities | Collaborators |
|---|---|
| Display all the campsites registered by the owner | campsiteController |
| Allow owners to select a campsite to view its information | detailActivity |
| Allow owners to register a new campsite | campsiteEditActivity |

### **campsiteEditActivity**

| Responsibilities | Collaborators |
|---|---|
| Allow owners to edit campsite information such as name, description, maximum occupancy, price, tags, and amenities | Campsite |
| Allow owners to register a new campsite | campsiteController |
| Allow owners to set and update campsite availability | Availability |
| Allow owners to set the campsite location | Location |
| Allow owners to upload campsite images | Image |
| Allow owners to save campsite information | campsiteController |
| Display the generated QR code for the owner's campsite | QRCode, campsiteController |

### **campsiteController**

| Responsibilities | Collaborators |
|---|---|
| Get campsite information from Firebase | campsiteDB |
| Add new campsites to Firebase | campsiteDB |
| Update campsite information in Firebase | campsiteDB |
| Get a list of campsites based on search filters | campsiteDB |
| Get the campsites registered by a specific owner | User, campsiteDB |
| Generate a unique QR code for each campsite | QRCode |
| Get the available dates for a campsite | Availability, campsiteDB |
| Retrieve campsite ratings | Rating, campsiteDB |
| Retrieve campsite information using a scanned QR code | QRCode, campsiteDB |

### **campsiteDB**

| Responsibilities | Collaborators |
|---|---|
| Store campsite information in Firebase | Campsite |
| Retrieve campsite information from Firebase | campsiteController |
| Update campsite information in Firebase | campsiteController |
| Remove campsite information from Firebase when requested by an admin | adminController |
| Store and retrieve campsite ratings | Rating |
| Store and retrieve campsite availability | Availability |

### **Campsite**

| Responsibilities | Collaborators |
|---|---|
| Keep the campsite's name, description, price, tags, maximum occupancy, and amenities | |
| Keep the campsite's geographical location | Location |
| Keep the campsite's available dates | Availability |
| Keep the campsite's ratings | Rating |
| Keep the campsite's images | Image |
| Keep the campsite's QR code | QRCode |
| Keep the campsite's rules and cancellation policy | |
| Keep the campsite owner's information | User |

### **Availability**

| Responsibilities | Collaborators |
|---|---|
| Keep the available dates of a campsite | Campsite |
| Check if a campsite is available for selected dates | Reservation |
| Keep the dates that have already been booked | Reservation |

### **Rating**

| Responsibilities | Collaborators |
|---|---|
| Keep the rating given to a campsite by an entrant | User |
| Keep the rating value | |
| Keep the campsite associated with the rating | Campsite |

### **QRCode**

| Responsibilities | Collaborators |
|---|---|
| Keep the unique QR code associated with a campsite | Campsite |
| Keep the campsite reference associated with the QR code | Campsite |
| Provide the campsite reference when the QR code is scanned | qrActivity |

### **Location**

| Responsibilities | Collaborators |
|---|---|
| Keep the geographical coordinates of a campsite | Campsite |
| Provide the campsite location to be displayed on a map | detailActivity |

### **Image**

| Responsibilities | Collaborators |
|---|---|
| Keep the information of images uploaded by campsite owners | Campsite |
| Keep the information of profile images uploaded by users | User |
| Keep the image's storage reference | |
| Keep the user associated with the image | User |
