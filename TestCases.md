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

##Test case 3.1, User selects commit to base post on

When user wants to write a post.

### Input:
* User is logged in, has at least one public repository and has selected a repository to show commits of (TC1.1, TC1.2, TC2.1, TC2.2).
* User selects a commit to base new post on.

### Output:
* User is presented with form to create new post.

***

##Test case 3.2.1, New post without Title or Content

When user wants to save new post.

### Input:
* User is at form to create new post (TC3.1).
* User leaves both title and content input fields empty.

### Output: 
* Nothing is saved, user is presented with message: "Please enter a title and some content to save new post.".

***


##Test case 3.2.2, New post without Title

When user wants to save new post.

### Input:
* User is at form to create new post (TC3.1).
* User leaves title input field empty.

### Output: 
* Nothing is saved, user is presented with message: "Please enter a title to save new post.".
* Content textarea retains its value.

***

##Test case 3.2.3, New post without Content

When user wants to save new post.

### Input:
* User is at form to create new post (TC3.1).
* User leaves title content input field empty.

### Output: 
* Nothing is saved, user is presented with message: "Please enter some content to save new post.".
* Content textarea retains its value.

***

##Test case 3.3, Successful saving of new post

When user wants to save new post.

### Input:
* User is at form to create new post (TC3.1).
* User writes something into both title and content input fields.

### Output: 
* Post is saved, user is redirected to start page and shown message: "Post successfully saved.".
