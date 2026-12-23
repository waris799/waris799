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
**How could CGPA Studio explain why two semesters count differently?**  
It could show the credit hours beside each semester’s GPA. A 3.00 GPA over 18 credits and a 4.00 GPA over 6 credits would give a CGPA of **3.25** because the first semester carries three times the weight.
<!-- design-note:end -->

<!-- code-example:start -->
<details>
<summary><strong>Python example</strong> · Could a student reach a 3.50 CGPA next semester?</summary>

Starting with a 3.25 CGPA over 24 credits, a student would need a 4.00 GPA across the next 12 credits to reach 3.50. A target of 3.60 would require a 4.30 GPA, which exceeds the 4.00 scale.

```python
def required_gpa(current_cgpa, credits_done, next_credits, target):
    points_needed = target * (credits_done + next_credits)
    points_earned = current_cgpa * credits_done
    return (points_needed - points_earned) / next_credits

assert required_gpa(3.25, 24, 12, target=3.50) == 4.00
assert required_gpa(3.25, 24, 12, target=3.60) > 4.00
```

</details>
<!-- code-example:end -->
