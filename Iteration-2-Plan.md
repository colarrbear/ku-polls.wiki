## Goal 

Enhance the functionality by adding an end date to polls, improving navigation and page layout, and introducing methods to query polls using methods instead of directly testing attributes. Another key objective is to externalize configuration data for better security and portability. Automated testing will also be implemented in this iteration.

## Milestone

1. End date feature added to polls
2. Improved navigation and user interface
3. Externalized configuration data for security
4. Tests running successfully

## Features

1. Implement an end date for polls. Voting will only be allowed during the voting period, which ends on the specified end date.
2. Visitors are unable to vote or see the poll questions until they are published.
3. If visitors attempt to vote or access unpublished poll questions, they will be redirected to the polls index page.
4. Visitors can more easily navigate from the detail or results page back to the polls index page.

## Acceptance Criteria

1. The polls home page presents a list of available polls, specifically the questions that are currently within the polling period.
2. Visitors can choose an available poll and cast their vote for a selected option, ensuring that their vote is accurately recorded.
3. All navigation links operate correctly without any issues.
4. All unit tests have successfully passed.
5. The CSS styling is effective, ensuring that the page text is clear and easy to read.
6. All work has been thoroughly checked, reviewed, and committed to GitHub.

## Tasks

See [Iteration 2 tasks](https://github.com/users/colarrbear/projects/1/views/2)