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
**How could the SQL Query Optimizer Simulator catch a rewrite that drops a sale?**  
It could test both queries on a table where two customers bought tea. For a query without `ORDER BY`, the simulator could ignore row order and check that tea still appears twice.
<!-- design-note:end -->

<!-- code-example:start -->
<details>
<summary><strong>Python example</strong> · Checking a SQL rewrite with SQLite</summary>

On this sample, replacing `OR` with `IN` keeps both tea purchases. Adding `DISTINCT` hides one. Python's `Counter` makes the difference visible by counting each result row.

```python
import sqlite3
from collections import Counter

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales (item TEXT)")
db.execute("INSERT INTO sales VALUES ('tea'), ('milk'), ('tea'), ('rice')")

def rows(sql):
    return Counter(db.execute(sql))

original = rows("SELECT item FROM sales WHERE item = 'tea' OR item = 'milk'")
rewrite = rows("SELECT item FROM sales WHERE item IN ('tea', 'milk')")
lossy = rows("SELECT DISTINCT item FROM sales WHERE item IN ('tea', 'milk')")

assert original == rewrite
assert original != lossy
db.close()
```

</details>
<!-- code-example:end -->
