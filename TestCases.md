##Test case 1.1, Click login button, redirect to GitHub

When user wants to login.

### Input:
* User navigates to application.
* User clicks button with text "Login with GitHub".

### Output: 
* User is sent to GitHub to authenticate the application.

***

##Test case 1.2, User authenticates application at GitHub

When user authenticates application.

### Input:
* User approves the applications use of its public data.

### Output:
* User is sent back to logged in application.

***

##Test case 2.1, Logged in application

When user is logged in to application

### Input:
* User is logged in (TC1.1, TC1.2).

### Output: 
* User is presented with list of all public repositories he or she has on GitHub.

***

##Test case 2.2, User selects repository from list

When user want to see list of repository commits.

### Input:
* User is logged in and is has at least one public repository (TC1.1, TC1.2, TC2.1).
* User clicks on repository name.

### Output: 
* User is presented with a list of all commits in selected repository.

***

