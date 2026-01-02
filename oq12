# AI-Powered Career Recommendation System
# Quality Assurance Project – MEC
# This code implements the career recommendation requirement

def recommend_career(gpa, subject_scores):
    """
    This function recommends a career path based on GPA
    and average subject scores.
    """

    # Initialize total score
    total_score = 0

    # Loop through subject scores
    for score in subject_scores:
        total_score += score

    # Calculate average score
    average_score = total_score / len(subject_scores)

    # Decision making using if-else conditions
    if gpa >= 3.5 and average_score >= 80:
        return "Engineering or Data Science"
    elif gpa >= 2.5 and average_score >= 65:
        return "Business or IT"
    else:
        return "Foundation or Skill-Based Programs"


# -------------------------------
# Program Execution (Test Cases)
# -------------------------------

students = [
    {"gpa": 3.8, "scores": [85, 90, 80]},
    {"gpa": 2.8, "scores": [70, 68, 72]},
    {"gpa": 2.0, "scores": [55, 60, 50]}
]

for student in students:
    recommendation = recommend_career(student["gpa"], student["scores"])
    print("GPA:", student["gpa"])
    print("Average Score:", sum(student["scores"]) / len(student["scores"]))
    print("Recommended Career:", recommendation)
    print("-----------------------------")
