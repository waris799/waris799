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
**What if Fixly saves a report but the resident loses signal before seeing the confirmation?**  
The app could assign each report a unique ID before sending it and reuse that ID on retries. If the server already has the report, it could return the original tracking number without opening a second case.
<!-- design-note:end -->

<!-- code-example:start -->
<details>
<summary><strong>Python example</strong> · Calculating lift for tea and honey</summary>

Of 100 baskets, 20 contain tea and 10 contain honey. If shoppers chose the two independently, we'd expect 2 baskets with both. Seeing 6 instead gives a lift of 3.

```python
def lift(*, total, first, second, both):
    if not (0 < first <= total and 0 < second <= total):
        raise ValueError("Each product must appear in at least one basket.")
    if not max(0, first + second - total) <= both <= min(first, second):
        raise ValueError("Inconsistent basket counts.")
    return both * total / (first * second)

counts = dict(total=100, first=20, second=10)
assert lift(**counts, both=6) == 3
assert lift(**counts, both=2) == 1
```

</details>
<!-- code-example:end -->
