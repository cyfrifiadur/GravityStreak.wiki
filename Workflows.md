## Creating a new task in the project

- Tasks are documented in issues. 
- In the issues tab create a new issue with a title of the form "Category: task".
- Give a user story description or regular description if not possible
- If possible define the acceptance criteria (preferable in GIVEN, WHEN, THEN format)
- Move the issue into the GravityStreak project board in the to-do tab and prioritise among the rest

## Implementing a new feature

- For each ticket done remember to pick up a review if there are any
- Create a task as above if necessary
- Checkout a new branch with a name of the form "TicketXX_description"
- Define the acceptance criteria using the BDD Gherkin language (see https://behave.readthedocs.io/en/latest/)
- Use BDD/TDD process to develop the feature
- If the ticket is taking to long to implement consider splitting it out into multiple tickets as appropriate
- Create a pull request and link it to the ticket
- Put the ticket in review

## Reviews

- Pick up a ticket from the review column
- Carry out review as appropriate
- Either put it through rework or approve it (merge the pull request and delete the branch)
- Move ticket to appropriate column