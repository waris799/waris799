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
**How could CGPA Studio handle a course while its grade is pending?**  
It could leave the course out of both grade points and counted credits until the result arrives. A three-credit course with a confirmed F would count for three credits and zero grade points, so students could see why a pending grade and a failing grade affect CGPA differently.
<!-- design-note:end -->

<!-- code-example:start -->
<details>
<summary><strong>Python example</strong> · Checking for data leakage in product photos</summary>

Each pair contains an item ID and a photo filename. Item A appears in both sets under different filenames. Moving its second photo into training keeps the test set separate by item.

```python
def shared_items(train, test):
    train_ids = {item for item, photo in train}
    test_ids = {item for item, photo in test}
    return train_ids & test_ids

train = [("A", "front.jpg"), ("B", "label.jpg")]
test = [("A", "back.jpg"), ("C", "box.jpg")]

assert shared_items(train, test) == {"A"}
assert not shared_items(train + [test[0]], test[1:])
```

</details>
<!-- code-example:end -->
