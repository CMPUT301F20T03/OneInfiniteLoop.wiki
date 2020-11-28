## Black Box Testing
We are using black box testing to verify and validate our maps. The methods of black box testing we are using are **smoke testing** and **error guessing**. Here you will find our official test case table.

### **Test Case Table**

| TID | Input Parameter(s) | Description| Expected Result | Actual Result
| --- | --- | --- | --- | --- | 
| 1 | Adding book with camera photo | Testing US 01.01.01 / US 08.01.01 | Book is added with photo from camera | Book is added with photo from camera * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/AddingPhotoWithCamera|

| 2 | Adding book with gallery photo| Testing US 01.01.01 / US 08.01.01 | Book is added with photo from gallery | Book is added with photo from gallery * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/AddingPhotoWithGallery|

| 3 | Adding book and viewing and Deleting Personal photo added with camera | Testing US 01.01.01 / US 01.06.01 / 08.02.01/ US 08.03.01 | Book is added with default photo | Book is added with default photo * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/DeletePersonalPhotoInBookWithCamera|

| 4 | Adding book and viewing and Deleting Personal photo added from gallery | Testing US 01.01.01 / US 08.02.01/ US 08.03.01 | book is added with default photo | book is added with default photo * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/DeletePersonalPhotoInBookAddedWithGallery|

| 5 | Editing and update default book image with camera | Testing US 01.06.01 / US 08.01.01 | Book has a new image added from camera | Book has a new image from camera * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/|EditDefaultPhotoInBookWithCamera |

| 6 | Editing and updating default book image with gallery | Testing US 01.06.01 / US 08.01.01 | Book has a new image added from gallery | Book has a new image from gallery * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/EditDefaultPhotoInBookWithGallery|

| 7 | Editing and updating book that has an image already with camera | Testing US 01.06.01 / US 08.01.01 / US 08.02.01 / US 08.03.01 | Book has a new image added from camera | Book has a new image from camera * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/EditDefaultPhotoInBookWithCamera|

| 8 | Update book that has an image already with image from gallery | Testing US 01.06.01 / US 08.01.01 / US 08.02.01 / US 08.03.01 | Book has a new image added from gallery | Book has a new image from gallery * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/UpdatePhotoinEditBookWithGallery |

| 9 | Editing and update book by deleting image added with camera| Testing US 01.06.01 / US 08.01.01 / US 08.02.01 / US 08.03.01 | Book has image deleted and has default photo set | Book has image deleted and has default photo set * **Screenshots:** https://github.com/CMPUT301F20T03/OneInfiniteLoop/tree/master/ManualTestingScreenshots/UpdatePhotoinEditBookWithGallery|

| 10 | Editing and update book by deleting image added with gallery | Testing US 01.06.01 / US 08.01.01 / US 08.02.01 / US 08.03.01 | Book has image deleted and has default photo set | Book has image deleted and has default photo set |
