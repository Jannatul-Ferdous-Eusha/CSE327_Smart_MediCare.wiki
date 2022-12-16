# Use Cases

## Use Case 1

**Use Case Name**: User wants to log in to use the system <br>
**Actor:** User <br>
**Description:**
1. Sign in or log in to the system
2. Check user id and password for authentication
3. Save ID and password
4. Remember password

**Exception:**
1. Required page not found
2. No database connection

**Precondition:**
1. URL of login page from the web browser

**Postcondition:**
1. Successful- User successfully logged into the system.
2. Unsuccessful- Failed to log in, stays on the same page, page unresponsive
3. Exception- Stay on the same page if possible

## Use Case 2

**Use Case Name**: Create User Account <br>
**Actor:** User <br>
**Description:**
1. Provides all the necessary information for the user account
2. Wants to use all the services through the profile account.

**Exception:**
1. Required page not found
2. No database connection

**Precondition:**
1. URL of login page from the web browser
2. Login to the system.

**Postcondition:**
1. Successful- User successfully created his/her own profile in the system
2. Unsuccessful- Page unresponsive
3. Exception- Stay on the same page if possible

## Use Case 3

**Use Case Name**: Find the nearest hospital location <br>
**Actor:** User <br>
**Description:**
1. User logs into the system
2. Searches for all the close hospitals around his area.
3. Wants the system to help him find out the closest hospital

**Exception:**
1. Required page not found
2. No database connection

**Precondition:**
1. URL of login page from the web browser
2. Log in to the system.
3. Must have a user profile
4. Search by area

**Postcondition:**
1. Successful- User finds the closest hospital near his/her area
2. Unsuccessful- No hospitals were found, page unresponsive
3. Exception- Stay on the same page if possible
