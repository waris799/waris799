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
**How could Fixly show a report's progress to residents?**  
A timeline could show when a report was received, assigned and resolved. If a repair needs another visit, the timeline could explain the delay and keep the original tracking number.
<!-- design-note:end -->

<!-- code-example:start -->
<details>
<summary><strong>Python example</strong> · Ordering Fixly reports by age</summary>

This illustrative example sorts open reports by minutes waiting, so the oldest appears first.

\`\`\`python
def minutes_open(reports):
    return sorted(
        (minutes, ticket) for ticket, minutes in reports
    )[::-1]

reports = [("F12", 15), ("F19", 42), ("F25", 8)]
assert minutes_open(reports)[0] == (42, "F19")
assert minutes_open([]) == []
\`\`\`

</details>
<!-- code-example:end -->
