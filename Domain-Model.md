## Iteration 1 Domain Model

![domain diagram](https://github.com/user-attachments/assets/ca9b5dfa-4010-428d-9e5e-5065f6ff2182)

The domain model for the project includes four key entities:

* **Question:** A query posed to users.
* **Choice:** The options provided for users to select from in response to a particular question.
* **Vote:** The selection made by a user from the available choices for a specific question.


## Iteration 3 Domain Model

![domain diagram-7](https://github.com/user-attachments/assets/b7655854-de35-44f9-a1bc-b74befa4df3f)

```
def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        return Vote.objects.filter(choice=self).count()
```



**User** and **Vote** can be used to count the number of votes for a given choice by calling the votes() method on a Choice object. This method returns the number of votes for the choice by filtering the Vote model for votes associated with the choice. The count of votes is then returned by the method.