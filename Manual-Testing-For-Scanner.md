## Black Box Testing
We are using black box testing to verify and validate our scanner. The methods of black box testing we are using are **smoke testing** and **error guessing**. Here you will find our official test case table.

### **Test Case Table**

| TID | Input Parameter(s) | Description| Expected Result | Actual Result
| --- | --- | --- | --- | --- | 
| 1 | ISBN photo of valid book | Testing US 01.02.01 | Book description is displayed | Book description is displayed ||
| 2 | ISBN photo of valid book but picture not clear | Testing US 01.02.01 | Book description is not displayed and user is alerted to try taking another picture | Book description is not displayed and user is alerted to try taking another picture ||
| 3 | ISBN photo of valid book and owner lends accepted book to borrower | Testing US 06.01.01 | Owner is notified of success in lending book | Owner is notified of success in lending book ||
| 4 | ISBN photo of valid book and borrower borrows accepted book from owner after owner has verified | Testing US 06.02.01 | Borrower is notified of success in borrowing book | Borrower is notified of success in borrowing book ||
| 5 | ISBN photo of valid book and borrower returns borrowed book to owner | Testing US 07.01.01 | Borrower is notified of success in borrowing book | Borrower is notified of success in a accepting return of book ||
| 6 | ISBN photo of valid book and owner accepts return of book from borrower after borrower has verified | Testing US 07.02.01 | Owner is notified of success in accepting return of book | Owner is notified of success in accepting return of book ||
| 7 | Invalid barcode photo of valid book | Testing Invalid Case | Barcode is retrieved successfully, no action is done | Barcode is retrieved successfully, no action is done ||
| 8 | Can't Detect Barcode | Testing Invalid case | Camera stays on and continues to look for barcode | Camera stays on and continues to look for barcode ||
