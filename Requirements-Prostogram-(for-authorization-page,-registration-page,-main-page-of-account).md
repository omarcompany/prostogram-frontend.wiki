This is the link on  google disk with information of functionality requirements for Prostogram app. 

[Functionality requirements Prostogram](https://docs.google.com/spreadsheets/d/1TIx4Im5bYS0Ssq2E8SLo2giD9ZaSJMirjCRreg4-EOM/edit?usp=sharing)

[Prostogram app](https://prostogram.fvds.ru/)


<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>


| Number of rule  | Parts  |  Description  |
| ------------- | ------------- |  ------------- |
Authorization page
1 | Field Email | Checking the availability of email in the databaseWhen you enter an email that is not in the database, the field is colored red, the text with the error "Email does not exist" is displayed under the field in red.
2 | Field Password | Validation check with the database with an existing email - password pairWhen you enter a password that is not related to the email - password pair, the field is colored red, and the text with the error "Invalid password" is displayed under the field in red.
3 | Button "Show password" | Located in the password field When tapping on the button in the inactive state, the entered password is displayed When tapping on the button in the active state, the entered password is hidden
4 | Button "Forgot password?" | Appears when returning an error when entering a password After tapping on the button, a password reset pop-up window opens
5 | Button prostogram | Is active, refreshing current page when you click
6 | Button Sign Up | Is active, switching into registration page
7 | Button Sign In | Active after filling in the required fields Inactive (not clickable) if one or more required fields are not filled inWhen you tap on the Sign In button in the active state, you are redirected to the main account page
   Password Reset pop-up window
8 | Window close button | When tapping, the window closes, the changes are not saved
9 | Message title | Title with the text "Enter email to reset password"
10 | Field Email | Checking the presence of  email with a databaseWhen you enter  email that is not in the database, the field is colored red, the text with the error "Email does not exist" is displayed under the field in red.When entering a password that does not meet the requirements, the text with the error "Incorrect email" is displayed under the field in red.
11 | Button submit | Active if all required fields are filled inInactive (non-clickable) if required fields are not filled in or specified incorrectly
   Password Reset Confirmation Window
12 | Window close button | When tapping, the window closes
13 | Tittle in window | Text " To email "specified email" password reset link sent"
14 | Sending a link | A password reset link is sent to the specified email, which, when clicked, opens a window for selecting a new password for the specified email.
  New Password Selection window
15 | Field "New Password" | Only Latin letters, numbers, When tapping on the field, a window with level security of  password  displayed.The length is not less than 5 and not more than 50 characters.Mandatory presence of a digit in the password.When entering a password that does not meet the requirements, the field is colored red, the text with the red error "Enter the correct password" is displayed under the field When entering a password that was until reset, the error "This password was specified earlier. Enter another"
16 | Field "Repeat password" | The password must repeat the password specified in the first field. If the password differs from the one specified in the first field, an error is returned: "The password does not match the one entered in the first field "
17 | Button "Submit" | Active if all required fields are filled inInactive (not clickable) if the required fields are not filled in or specified incorrectly
   Registration page
18 | Field email | Enter characters from 5 to 50, only Latin letters, @, dot, numbers.When entering invalid characters, the field is colored red, the text with the error "Enter the correct email" is displayed in red at the bottom of the fieldIf you enter less than 5 characters, the text with the error "Enter the correct email" is displayed in redIf you enter more than 50 characters, the text with the error "Enter the correct email" is displayed in red.When you enter  email that exists in the database, the text with the error " Mail with this address already exists" is displayed in red
19 | Field password | Only Latin letters, numbers, When tapping on the field, a window with level security of  password  displayed.The length is not less than 5 and not more than 50 characters.Mandatory presence of a digit in the password.When entering a password that does not meet the requirements, the field is colored red, the text with the red error "Enter the correct password" is displayed under the field
20 | Field nickname | Enter letters, numbers, special characters.Input of at least 3 and no more than 20 charactersChecking for the uniqueness of the nickname.When entering a nickname that does not meet the requirements, the field is colored red, the text with the red error "Enter the correct nickname" is displayed under the field When you enter a un-unique nickname, the field turns red, the text with the red error "This nickname is busy, enter another one" is displayed under the field. When entering obscene and prohibited words (mate, drugs and other prohibited), the text with the red error "Enter the correct nickname" is displayed.
21 | Button prostogram | Is active,implementing of switching to the  Sign in page after clicking
22 | Button Sign Up | Active after filling in all required fields.Inactive (not clickable) if one or more required fields are not filled in.When tapping in the active form, a window opens with a message about successful registration An account activation link is sent to the entered email.When you tap on the link, the account is activated, the transition to the authorization page is carried out
23 | Button Sign In | Is active after filling  all mandatory fields, Implmenting of swithing to the main page of account after clicking
24 | Button Have an Account Already? Sign in | Is activeImplementing of switching to the Sign In page after clicking
  Main page of account
25 | Button Prostogram | Refreshing of main page of account after clicking
26 | Button Logout | Is Active Implementing of logout from current account Implementing of switching to the Sign In page
27 | Avatar | Displaying a previously selected avatar, displaying the edit icon when hovering the cursor over the avatar area,opening of window with files on devices of users with choosing of avatar
28 | Button of changing nickname and description | Opening of pop-up window after clicking on the edit icon of  changing nickname and descriptions with nickname and description fields, in pop-up window also button Save and icon for closing window
29 | Button Add Photo | Opening of pop-up window after clicking on the icon of adding photos with field "Name of photo", button Choose a file, button Create, button/icon for closing of window
   Nickname Editing window
30 | Field Nickname | The starting state of the field - the nickname entered during registration is displayed Nickname can be changed Input of  letters, numbers, special characters.Input of at least 3 and no more than 20 charactersChecking for the uniqueness of the nickname.When entering a nickname that does not meet the requirements, the field is colored red, the text with the red error "Enter the correct nickname" is displayed under the field When entering a non-unique nickname, the field turns red, the text with the red error "This nickname is busy, enter another one" is displayed under the field. When entering obscene and prohibited words (mate, drugs and other prohibited), the text with the red error "Enter the correct nickname" is displayed.
31 | Button "Save" | Active when filling in required fieldsInactive if one or more required fields are not filled in.When tapping on the button in the active state, the window closes, the changes are saved
32 | Button close window | ActiveWhen you tap on the button, the window closes, the changes are not saved
   Description/Status Editing Window
33 | Field  Description/Status | Optional to fill in. Enter letters, numbers, special characters.Entering no more than 50 characters. When entering a description/status that does not meet the requirements, the field is colored red, the text with the red error "Incorrect input" is displayed under the field. When entering obscene and prohibited words (mate, drugs and other prohibited), the text with the red error "Enter the correct nickname" is displayed.
34 | Button "Save" | Active when filling in required fieldsInactive if one or more required fields are not filled in.When tapping on the button in the active state, the window closes, the changes are saved
35 | Button close window | ActiveWhen you tap on the button, the window closes, the changes are not saved
   Interactions with published photos
36 | Button Delete with icon of trash | When you focus on a published photo, the trash icon appears, when you remove the focus, it disappears, when you click on the icon, the photo is removed from the account
37 | Button Edit with icon of pencil | When you focus on a published photo, a pencil icon appears in left high corner of photo, and when you remove the focus, it disappears.Clicking on the icon opens the name editing window
38 | Button Like with icon of heart | After clicking on icon of heart, the icon changing the color and a counter appears with the quantity of users that liked the photo
  Window of adding files
39 | Field Name of photo | Entering letters, numbers, special charactersInput of at least 3 and no more than 20 charactersWhen entering invalid characters, the field turns red, an error is displayed under the field with the text "Enter the correct name of the photo". When entering obscene and prohibited words (mate, drugs and other prohibited), the text with the red error "Enter the correct nickname" is displayed
40 | Button choose file | After clicking opens selection of files on the devices of users
41 | Button Create | Active, provided all required fields are filled in and the photo is selectedInactive (not clickable) if one or more fields are not filled in or a photo is not selectedWhen tapping on the active button, the window closes, the changes are saved
42 | Button/icon close windon | Window closing after clicking, changes don't  saving
   Deletion Confirmation Window
43 | Button Yes | Active, when clicked, the file is deleted. It is not displayed on the main page
44 | Button No | Active, the file is not deleted when clicked. The photo continues to display on main page
45 | Button close window | Window closing after clicking, changes don't  saving
