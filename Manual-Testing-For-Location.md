## Black Box Testing
We are using black box testing to verify and validate our maps. The methods of black box testing we are using are **smoke testing** and **error guessing**. Here you will find our official test case table.

### **Test Case Table**

| TID | Input Parameter(s) | Description| Expected Result | Actual Result
| --- | --- | --- | --- | --- | 
| 1 | Owner sets a location with a valid address | Testing US 09.01.01/ US 09.02.01 | Borrower views the location the owner set | Borrower is able to view the location owner has set |
| 2 | Owner sets a location with no address| Testing US 09.01.01/ US 09.02.01 | Borrower views the location but marker does not have a title with an address | Borrower views the location but marker does not have a title with an address |
| 3 | Owner does not set a location | Testing US 09.01.01/ US 09.02.01 | Toast showing owner has not set the location yet | Toast showing owner has not set the location yet |
| 4 | Owner sets a location and opens the map again | Testing US 09.01.01 | There is a marker on the location that was previously set | There is a marker on the location that was previously set |
| 5 | Owner updates previous location | Testing US 09.01.01 / US 09.02.01 | Borrower sees updated location | Borrower sees updated location |
| 6 | Owner does not place a marker and clicks on save location | Testing US 09.01.01 | Toast advising user to place a marker first | Toast advising user to place a marker first |