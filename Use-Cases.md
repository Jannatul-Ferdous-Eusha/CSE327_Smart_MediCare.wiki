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

## Use Case 4

**Use Case Name**: Find vacant hospital beds/ICUs <br>
**Actor:** User <br>
**Description:**
1. User logs into the system
2. Searches for the available hospital bed/ICU lists
3. Searches individually for a certain hospital to check if any seats are available.

**Exception:**
1. Search page not responding
2. No database connection

**Precondition:**
1. URL of login page from the web browser
2. Must log in to the system.
3. Must have a user profile

**Postcondition:**
1. Successful- User sees the list of vacant hospital beds/ICUs
2. Unsuccessful- Page unresponsive, no result found
3. Exception- No vacant beds are available


## Use Case 5

**Use Case Name**: Book a hospital bed/ICU <br>
**Actor:** User <br>
**Description:**
1. User logs into the system
2. Searches for the available hospital bed/ICU lists
3. Wants to book a bed for himself/patient

**Exception:**
1. Search page not responding
2. No database connection

**Precondition:**
1. URL of login page from the web browser
2. Must log in to the system.
3. Must have a user profile

**Postcondition:**
1. Successful- User successfully books a hospital bed/ICU
2. Unsuccessful- Booking unsuccessful, no result found
3. Exception- No vacant beds are available

## Use Case 6

**Use Case Name**: Find the details about the hospital services <br>
**Actor:** User <br>
**Description:**
1. User logs into the system
2. Searches for the available services of an individual or multiple hospitals
3. Searches for details about doctors and hospital staff.

**Exception:**
1. Search page not responding
2. No database connection

**Precondition:**
1. URL of login page from the web browser
2. Must log in to the system.
3. Search by the hospitals to find their service details

**Postcondition:**
1. Successful- User sees the list of doctors and staff and the service of a hospital.
2. Unsuccessful- No page found, no result found
3. Exception- Informations are restricted

## Use Case 7

**Use Case Name**: Wants to pay the bill for the booking <br>
**Actor:** User <br>
**Description:**
1. User logs into the system from his profile.
2. Books a bed/ICU from the web application.
3. Wants to make the payment through the system

**Exception:**
1. Search page not responding
2. No database connection

**Precondition:**
1. URL of login page from the web browser
2. Must log in to the system from the user profile.
3. Must provide proper and valid input.

**Postcondition:**
1. Successful- Successfully paid the bill
2. Unsuccessful- Payment failed