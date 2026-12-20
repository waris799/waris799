# Mirza Muhammad Waris Ali

I build Python backends and mobile apps. I'm studying computer science at Riphah International University in Sahiwal and expect to graduate in June 2027.

**I'm looking for an internship in backend development or applied AI.**  
[warismughal799@gmail.com](mailto:warismughal799@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mirza-muhammad-waris-ali-059bb82b2/)

## What I'm working on

**Fixly** is my final-year project. I'm building a civic reporting app that uses AI to route complaints to the right local authority. Residents can report a problem once without having to work out which office handles it.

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
**How could Fixly handle a report that fits two departments?**  
One option is to give the resident a single tracking number and let staff transfer the report internally. That keeps the full history in one place and saves the resident a second submission.
<!-- design-note:end -->

<!-- code-example:start -->
<details>
<summary><strong>Python example</strong> · Counting product pairs in shopping baskets</summary>

If a shopper buys two packs of tea and one carton of milk, that basket should count once toward the milk and tea pair. A set removes duplicates, and sorting gives the pair the same key in either order.

```python
from collections import Counter
from itertools import combinations

baskets = [["tea", "milk", "tea"], ["milk", "bread", "tea"]]
pairs = Counter(
    pair
    for basket in baskets
    for pair in combinations(sorted(set(basket)), 2)
)

assert pairs["milk", "tea"] == 2
```

</details>
<!-- code-example:end -->
