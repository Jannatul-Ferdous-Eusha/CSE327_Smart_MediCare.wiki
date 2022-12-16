# Use Cases

## Use Case 1

**Use Case Name**: User wants to log in to use the system <br>
**Actor:** User <br>
**Description:**

* Sign in or log in to the system
* Check user id and password for authentication
* Save ID and password
* Remember password

**Exception :**
1.	Required page not found
2.	No database connection

**Precondition:**
1.	URL of login page from the web browser

**Postcondition:**
1.	Successful- User successfully logged into the system.
2.	Unsuccessful- Failed to log in, stays on the same page, page unresponsive
3.	Exception- Stay on the same page if possible
