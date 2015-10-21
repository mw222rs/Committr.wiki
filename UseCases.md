List of use cases for Committr.

# UC1 Login with GitHub account

## Main scenario
1. Starts when a user wants to authenticate
2. System presents a button with text "Login using GitHub".
3. User presses the button.
4. System shows a pop-up window where the user can enter his GitHub credentials and login.
5. User enters correct GitHub credentials.
6. The system logs in the user and shows a success message 

## Alternate scenarios
* 5a. User enters incorrect credentials
  1. User is sent back to first page and the system shows error message.

# UC2 List all repositories

## Preconditions

User is logged in (UC1).

## Main scenario

1. User presses button "List all repositories"
2. System shows a list with all of the users repositories

# UC3 List all commits in repository

## Preconditions

User is logged in (UC1) and has chosen to list all repositories (UC2).

## Main scenario
1. User selects which repository he/she want to select
2. System lists all commits from in that repository.


# UC4 Select commit to base post on

## Preconditions

User is logged in (UC1), has chosen a repository from the repository list and chosen to list all commits (UC2&3).

## Main scenario
1. User selects which commit to base post on
2. System shows form for writing new post