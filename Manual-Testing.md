## Following is a list of user stories for which manual testing was done or will be done [Project Part 4]:

### **Books**

| Field | Description |
| --- | --- |
| Story ID | US 01.01.01 |
| Summary | User adds books |
| Description | As the owner, I want to add a book to my collection to be able to be borrowed (Title, Author, ISBN, date added, condition) |
| How Testing is Done | One or more of Title, Author, ISBN, Comments or Photo were added in Add Book Tab and it was verified if book was added |
| Test Example | [Title, Author, ISBN, Comments, Photo] = ["Book", "ARCHIT", "157864958", "", <Photo Included>] |
| Test Output | Instance of Book Class was successfully added and it is shown in Home Tab of App |

| Field | Description |
| --- | --- |
| Story ID | US 01.02.01 |
| Summary | Scan book status |
| Description | As an owner, I want the book description by scanning it off the book (at least the ISBN). |
| How Testing is Done | ISBN of books available online were scanned and it was verified by showing the user the ISBN obtained |
| Test Example | ISBN in the link "https://en.wikipedia.org/wiki/International_Standard_Book_Number#/media/File:EAN-13-ISBN-13.svg" was scanned using phone and emulator through webcam and it was shown at different angles |
| Test Output | ISBN is successfully scanned and sometimes ISBN is not scanned if user takes a blurry photo and user is prompted to take another photo |


| Field | Description |
| --- | --- |
| Story ID | US 01.03.01 |
| Summary | View book status |
| Description | As the owner, I want to view the status of a book (to see if it is requested or not) and as the borrower, I want to see if the book is available or not |
| How Testing is Done | Status of book is by default Available at first and this is verified through looking at Home Page and if user processes a request then status is changed accordingly and the owner can view it in Home and Borrower can view it in Requests |
| Test Example | Book status is changed through firebase |
| Test Output | Status is checked on phone in Home Page |

| Field | Description |
| --- | --- |
| Story ID | US 01.04.01 |
| Summary | Owner view their own books |
| Description | As the owner I would like to view the books that I have listed for borrowing |
| How Testing is Done | Books are added through Add Book Tab and then Books are checked in Home Tab |
| Test Example | After adding book in above user stories, home tab is clicked to view book and book is also viewed on firebase |
| Test Output | Book is added succefully and can be viewed by user |


| Field | Description |
| --- | --- |
| Story ID | US 01.05.01 |
| Summary | Filter / Sort users books |
| Description | As a user, I want to be able to filter my books (by borrowed or not), or sort them (by author, title, etc.) |
| How Testing is Done | Filters are applied using list box near Filter By label and sorted by Title, Author and ISBN using list box near Sort By label |
| Test Example | Filter By Accepted and Sort By ISBN is selected for user Archit |
| Test Output | Book is filtered and sorted accordingly |


| Field | Description |
| --- | --- |
| Story ID | US 01.06.01 |
| Summary | Owner edit books descriptions |
| Description | As the owner, I would like to edit books I have listed for borrowing |
| How Testing is Done | ISBN of books available online were scanned and it was verified by showing the user the ISBN obtained |
| Test Example | ISBN in the link "https://en.wikipedia.org/wiki/International_Standard_Book_Number#/media/File:EAN-13-ISBN-13.svg" was scanned using phone and emulator through webcam and it was shown at different angles |
| Test Output | ISBN is successfully scanned and sometimes ISBN is not scanned if user takes a blurry photo and user is prompted to take another photo |


| Field | Description |
| --- | --- |
| Story ID | US 01.07.01 |
| Summary | Owner removes borrowed books |
| Description | As the owner I would like to be able to remove my books from being borrowed |
| Story Points | 1 |
| Risk | Low |


### **User profile**

| Field | Description |
| --- | --- |
| Story ID | US 02.01.01 |
| Summary | Create user profile |
| Description | As an owner / borrower I need to create an account so that I can lend / borrow books |
| Story Points | 3 |
| Risk | Low |

| Field | Description |
| --- | --- |
| Story ID | US 02.02.01 |
| Summary | View user info |
| Description | As an owner I would like to view the profile of the borrower, and vice versa |
| Story Points | 2 |
| Risk | Low |

| Field | Description |
| --- | --- |
| Story ID | US 02.03.01 |
| Summary | Edit user info |
| Description | As a user, I would like to be able to edit my profile (likes / dislikes, username / password) |
| Story Points | 3 |
| Risk | Low |


### **Searching**

| Field | Description |
| --- | --- |
| Story ID | US 03.01.01 |
| Summary | Borrower search |
| Description | As the borrower, I would like to be able to search for books (perhaps via a keyword, or an ISBN) |
| Story Points | 8 |
| Risk | Medium |

| Field | Description |
| --- | --- |
| Story ID | US 03.02.01 |
| Summary | Borrower search only shows available books |
| Description | As the borrower, I want to search for books that are still available |
| Story Points | 2 |
| Risk | Low |


### **Requesting**

| Field | Description |
| --- | --- |
| Story ID | US 04.01.01 |
| Summary | Borrower requesting a book |
| Description | As a borrower, I would like to request a book for borrowing |
| Story Points | 8 |
| Risk | Medium|

| Field | Description |
| --- | --- |
| Story ID | US 04.02.01 |
| Summary | Borrower views requested / borrowed books |
| Description | As a borrower, I would like to view all of the books I have put in requests for, as well as books I have borrowed |
| Story Points | 5 |
| Risk | Low |

| Field | Description |
| --- | --- |
| Story ID | US 04.03.01 |
| Summary | Owner gets notification |
| Description | As an owner I would like to get notifications when a book of mine is requested (or a borrowed book is ready for return) |
| Story Points | 8 |
| Risk | High |

| Field | Description |
| --- | --- |
| Story ID | US 04.04.01 |
| Summary | Owner views requests on book |
| Description | As the owner I would like to view who has requested my book for borrowing |
| Story Points | 8 |
| Risk | Medium |


**Accepting**

| Field | Description |
| --- | --- |
| Story ID | US 05.01.01 |
| Summary | Owner responds to request |
| Description | As the owner I would like to be able to either accept (or decline) a request. If multiple requests, the app should auto-decline all requests that weren't accepted |
| Story Points | 13 |
| Risk | Medium |

| Field | Description |
| --- | --- |
| Story ID | US 05.02.01 |
| Summary | Borrower notified when requesting books |
| Description | As the borrower, I would like to be notified if a book I requested was accepted or not |
| Story Points | 8 |
| Risk | High |

| Field | Description |
| --- | --- |
| Story ID | US 05.03.01 |
| Summary | Borrower views accepted requests |
| Description | As the borrower I would like to view a list of the books that have been accepted (and ready for a pickup)|
| Story Points | 8 |
| Risk | Medium |


### **Borrowing**

| Field | Description |
| --- | --- |
| Story ID | US 06.01.01 |
| Summary | Owner scans ISBN code to hand over book |
| Description | As the owner I would like to scan book ISBN code to denote book as borrowed (and then give book to borrower) |
| Story Points | 13 |
| Risk | High |

| Field | Description |
| --- | --- |
| Story ID | US 06.02.01 |
| Summary | Borrower scans ISBN code to accept book |
| Description | As the borrower I would like to confirm I have borrowed book by scanning the book ISBN code and thus recording the acceptance of book |
| Story Points | 13 |
| Risk | High |

| Field | Description |
| --- | --- |
| Story ID | US 06.03.01 |
| Summary | Borrower tracks borrowed books |
| Description | As the borrower I would like to track and view a list of books I am borrowing while listing description and owner username of each book |
| Story Points | 8 |
| Risk | Medium |


### **Returning**

| Field | Description |
| --- | --- |
| Story ID | US 07.01.01 |
| Summary | Borrower scans ISBN code to return book |
| Description | As the borrower I would like to track return of book by scanning the book ISBN code to denote the book as available (and then give book to owner) |
| Story Points | 13 |
| Risk | High |

| Field | Description |
| --- | --- |
| Story ID | US 07.02.01 |
| Summary | Owner scans ISBN code to confirm receipt and change book status |
| Description | As the owner I would like to accept receipt of returned book and confirm its status as available for others to borrow by scanning the book ISBN code |
| Story Points | 13 |
| Risk | High |


### **Photographs**

| Field | Description |
| --- | --- |
| Story ID | US 08.01.01 |
| Summary | Owner attaches book photograph |
| Description | As the owner I would like to give an outlook of the quality of book for visual appeal by optionally attaching a photograph to a book of mine |
| Story Points | 8 |
| Risk | Medium |

| Field | Description |
| --- | --- |
| Story ID | US 08.02.01 |
| Summary | Owner deletes book photograph |
| Description | As the owner I would like to delete any attached photograph for a book of mine that lacks appeal or is an old photograph |
| Story Points | 5 |
| Risk | Low |

| Field | Description |
| --- | --- |
| Story ID | US 08.03.01 |
| Summary | View book photograph |
| Description | As the owner I would like to view any attached photograph for a book to make sure everything seems right and as the borrower I would like to view photographs to check if the book I want to borrow is appealing and is what I want |
| Story Points | 5 |
| Risk | Low |


### **Location**

| Field | Description |
| --- | --- |
| Story ID | US 09.01.01 |
| Summary | Owner specifies meeting location |
| Description | As the owner I would like to specify a geo location on a map of where to receive a book when I accept a request on the book and thus sharing meeting location |
| Story Points | 8 |
| Risk | Medium |

| Field | Description |
| --- | --- |
| Story ID | US 09.02.01 |
| Summary | Borrower views meeting location |
| Description | As the borrower I would like to know pick up location of book and thus be able to view the geo location of where to receive a book |
| Story Points | 8 |
| Risk | Medium |
