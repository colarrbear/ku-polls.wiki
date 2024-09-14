## Goal

Enhance the voting system by implementing user authentication, ensuring that each user can only vote once per poll, and improving the overall user experience. Each poll should shows previous selected choice if the visitor is authenticated (logged in).

## Milestone

1. Ensure users can log in and log out.
2. Implement logic to restrict voting to one vote per user per poll.
3. Update the UI to show previous votes and confirmation messages.
4. Write unit tests to ensure all new features work as intended.


## Features

1. User Authentication
- Users must log in to submit or change their votes.
- Visitors can log in and log out.
2. Voting Restrictions
- Each authenticated user can only cast one vote per poll.
- Users can change their vote during the voting period.
3. Vote Confirmation
- Visual confirmation of votes submitted (e.g., a message indicating the vote has been recorded).
4. Previous Vote Display
When a user revisits a poll, their previous choice is pre-selected for easy reference.
5. Consistent UI Design
- A common base template for all poll pages, ensuring consistent header, footer, and CSS.
6. Event Logging
- Log important events such as logins, logouts, failed login attempts, and vote submissions.

note (from previous iteration):
- Anyone can view the list of polls and poll results (same as before)
- [Log](https://cpske.github.io/ISP/assignment/ku-polls/iteration3#logging) important events: login, logout, failed login, and submitting a vote.

## Acceptance Criteria

1. Users must be able to log in and log out successfully.
2. Each user can only vote once per poll, and votes can be changed.
3. Users receive confirmation messages upon voting.
4. Previous votes are displayed when a user revisits a poll.
5. The UI is consistent across all pages.
6. All specified events are logged correctly with relevant details.
7. Unit tests are written and pass successfully.

## Tasks
See [Iteration 3 tasks](https://github.com/users/colarrbear/projects/1/views/3)