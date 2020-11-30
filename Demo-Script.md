Ali

Archit

Harshit

Jacky

Michael

Tony

******General look around of the app**********
Welcome

Hello welcome to the demo video of booksies. → Ali My name is ...

Intro → Ali

Booksies is an android application that provides an integrated platform for borrowing and lending books. Users can use 

features such as a cloud database to enlist their books for borrowing and at the same time search for books to borrow from.

 The app comes with a built in camera scanner that simplifies the borrowing, lending and adding process through scanning 

the ISBN barcode. [Have github project page open]

Install app → Ali

There are two ways to install the app:

First you can clone the project repository, open the project and install the app from android studio. [show project in

 android studio and show the run button, but do not install the app]

Second method which is also displayed here is to go to the project repository on github, go to the actions tab and select

 the build workflow. Select the first result for the master branch. In the result you will find the application apk file

 delivered as an artifact. You can download and use this apk directly. [do these steps and use the apk to install the app]

Allow all permissions → Ali 

Since our app uses services such as location and camera, it will ask for permissions to access these services once it is 

installed. The permission prompts are seen upon installation and will not appear afterwards. Follow the permission prompts

 to allow appropriate permissions. [open the app and allow permissions]

Create account → Archit

Click on the create account button if your user does not exist in the firebase auth.

Password must be 6 characters and email must be of the correct syntax

Enter an easy username for login

Log in → Archit

Enter your registered username and password

This will log you in with the appropriate credentials 

Here you will see 5 different tabs available for use:

Home page where your owned books are listed

Page for Adding new books

Page for Scanning Book ISBNs for transactions 

Requests page wher your requests for borrowing books are shown

User profile page where you can see your user details and notifications

Add book manually -->Jacky

Click on add book icon on bottom bar

Here you can add books that other users are able to borrow

Enter into fields

The Merchant of venice

William Shakespeare

9780198328674

image can be attached using the camera or by uploading from your gallery

For this book we are going to add from the gallery

We are also able to delete the photo by clicking on the image and clicking the delete button on the top right

Now we’re just going to add an image again and then add the book

Add third book with isbn scanner →  Haren 

Scan ISBN 


                                                                       

Scanner Get book description for Me before you by Jojo Moyes and ISBN is shown on laptop screen. → Haren

Same example as above

View user profile → Tony

This page allows you to view your username contact information as well as notifications

Whenever a user make a request on your book or when one of your requests have been accepted, you will receive a 

notification and you can view that in this page 

Edit user profile → Tony

Allows users to edit their contact information, email addresses, and phone numbers

When you are done with all the update, clicking the ok button will bring you back to the user profile page with all the

 updated informations

View request list page → Archit

Then we have the Requested Tab where we display all the books we have requested to borrow.

Here we can track our requests and view if they are still requested, been accepted or confirmed to be borrowed by you.

You can delete your requests and view the location to pick up the accepted books.

You are able to sort by Title, Author or ISBN and filter the types of request through the spinner at the top.

Go back to home and edit the book you made typos in → Michael

If we go back to the home fragment we can see the list of all the books a person owns

The user can click and hold a book of their choosing to bring up an editing menu

The user can change any of the previously set fields and click “accept” to edit any changes you made , for the purposes of 

this video we will change the title to have the number 2 after it

Once you are satisfied with the changes you can click the accept button and notice the changes at the home screen

The user can also delete a book by going back into the book editing menu, clicking the delete button, and clicking yes on

 the alert

Logout→ Michael

The user can log out from anywhere in the app by clicking the log out button in the top right which will bring you back to

 the main activity

Closing → Ali

This concludes our demonstration of booksies. Thank you for taking the time to watch this video.

Checkpoint here, stop recording

You can go to the home view by pre

ssing on the home menu icon at the bottom left. In the home view you can see a list of books you own. You may sort the 

books by title, author or isbn

Or Filter the books by available, requested, accepted or borrowed. → Ali

**********Borrowing a book workflow**************

Login IShareMyBooks 123123 (Owner phone) --> archit

We will now be showing the process of borrowing a book

First we log in to an account that already has lots of books added

Have a few books already added of each status(available, requested, accepted, and borrowed)

already in this account

As you can see, this account already has some books added




-->1)Switch to Borrower phone

1)Login Booklover123 123123 (Borrower phone)

Have a few books already requested of each status Requested, Accepted, Borrowed

We have the same filtering process in the requests screen we see the list of books that a person owns,  some of which have

 been requested, accepted, and borrowed 

Open search activity and search for book added by IShareMyBooks

Opening the search activity will allow the user to search for all books that they do not own

Start typing a search string’. This search bar will search for a book by a regex expression will bring up all books which 

the title, author or isbn match the search string

Make request on available and an already requested book

Somewhere in France

The Lucky One

View books in request list and filter accepted requested borrowed

Clicking on the request icon will show the user a list of all the books they have requested

Sort by title to find the book you've just requested

You can filter the books by requested, accepted and borrowed, and you can sort the books by the title, author and isbn to

 search your requests much quicker

-->2)Switch to owner phone

See notification that IShareMyBooks has accepted your book request--> tony

Click on owner profile to view owner profile
   

Accept the request--> jacky

Set the map location

After we’ve accepted the request we click on the map button to set a meeting location

If you have location enabled, the maps will open to your last location, otherwise it’ll start zoomed out on the world

We click on a location to place a marker, and we can see the address of the marker if it has one if click on it

Then we click on save location

Now we exit from the maps

View user profile

See notification that Booklover123 requested your bookClick on borrower username to view their profile

Anywhere in the app if you see a username, you are able to click on the name and it will show that user’s contact 

information 

Back button on the top left will bring you back to the previous activity

-->3)Switch to borrower phone

View the pickup location and click on marker to view address-->michael

Once the users borrow request is accepted, and a valid pickup location is set by the owner, the borrower can view the 

pickup location of the book by clicking on the map icon underneath your accepted book

The two users have met up in real life-->haren

owner scans the isbn of his book

After the owner has accepted borrower’s request for a book, owner has to scan ISBN of the book to validate that owner is 

ready to give a book

The borrower then also validates that book has been borrowed by him by scanning the ISBN code. This uses a Borrower ID so

 only the borrower who’s request for book has been accepted can borrow it.

-->4)Switch to borrower phone

-- Haren

borrower scans the book to accept the book.

Book shows "borrowed" on request page now

-->6)switch to owner phone

The borrower can return a book back to the owner by scanning ISBN of the book and this uses a Borrower ID.

The owner then also validates that the book has been received by him by scanning the ISBN code. 

6)

Book shows "borrowed" on home page now

Start the return process now



