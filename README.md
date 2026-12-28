# Mirza Muhammad Waris Ali

I build Python backends and mobile apps. I'm studying computer science at Riphah International University in Sahiwal and expect to graduate in June 2027.

**I'm looking for an internship in backend development or applied AI.**  
[warismughal799@gmail.com](mailto:warismughal799@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mirza-muhammad-waris-ali-059bb82b2/)

## What I'm working on

**Fixly** is my final-year project in **mobile application development, AI, and machine learning**. I'm building an app that lets residents report a civic issue once, even if they don't know which local office handles it.

For example, a resident could write, “There's a pothole outside my school.” I'm exploring how a machine learning model could classify that report as road damage so Fixly can send it to the local roads department.

I'm also exploring whether product photos can help shoppers in local markets identify counterfeit or low-quality goods.

## Selected projects

| Project | What it does |
| --- | --- |
| **Blood Donation App** | Sends donors real-time alerts through Firebase when someone requests their blood group. |
| **CGPA Studio** | Calculates cumulative GPA semester by semester using a sliding grade-point scale. |
| **SQL Query Optimizer Simulator** | Demonstrates how a database can simplify a SQL query before execution. |
| **Product Co-occurrence Graph** | Visualizes which products appear together in a MongoDB dataset. |

## Tools I use

- **Backend** · Python, FastAPI, Django
- **Mobile** · Flutter, Dart, Firebase
- **Data** · MongoDB, MySQL, pandas, NumPy, scikit-learn

## Engineering notes

<!-- design-note:start -->
**How could I test a counterfeit detector on products it has never seen?**  
I could keep all photos of the same physical item in one dataset split. If the front of a box appears in training and the back appears in testing, the model might recognize that particular box and earn a misleadingly high score.
<!-- design-note:end -->

<!-- code-example:start -->
<details>
<summary><strong>Python example</strong> · One Fixly ticket, even after a retry</summary>

In this in-memory example, sending the same report twice returns the original ticket. Reusing its ID with a different description raises an error.

```python
from itertools import count

tickets = count(1001)
reports = {}

def submit(report_id, description):
    if report_id not in reports:
        reports[report_id] = (description, next(tickets))
    saved, ticket = reports[report_id]
    if saved != description:
        raise ValueError("This ID belongs to a different report.")
    return ticket

first = submit("R7", "Pothole on Main Road")
retry = submit("R7", "Pothole on Main Road")
assert first == retry == 1001
assert len(reports) == 1
```

</details>
<!-- code-example:end -->
