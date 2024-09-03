## Iteration 1 Domain Model

![domain diagram](https://github.com/user-attachments/assets/ca9b5dfa-4010-428d-9e5e-5065f6ff2182)

The domain model for the project includes four key entities:

* **Question:** A query posed to users.
* **Choice:** The options provided for users to select from in response to a particular question.
* **Vote:** The selection made by a user from the available choices for a specific question.


## Iteration 3 Domain Model

![domain diagram-4](https://github.com/user-attachments/assets/2495c732-ec76-4797-aaf6-affb9d6d2541)

```
def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        return Vote.objects.filter(choice=self).count()
```