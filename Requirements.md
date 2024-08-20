(to be completed)

## Functional Requirements

1. Users can view a list of all available polls.
2. Poll questions are presented with multiple choice options, where respondents select one option. Each poll question can have an optional start and end date to define the polling period.
3. If no start and end dates are specified for a poll, it remains open indefinitely.
4. Only authenticated users are permitted to submit a response to any poll question during the polling period.
5. Users can revisit the poll page to view and modify their responses anytime during the polling period.
6. Once a poll's end date is reached, users can no longer submit or modify responses.
7. Poll questions are not visible to respondents before the designated start date.
8. Anyone can view the results of a poll question after the start date, but only authorized users are allowed to vote.
9. Voting access can be restricted to users with a KU login.

## Non-functional Requirements

1. The application is designed to be portable, with a simple installation procedure.
2. Written in Python
3. Uses the Django web framework

