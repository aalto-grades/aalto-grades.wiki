### Assessment model

A model for producing the final grade of a particular course consisting of a graph that starts with the attainment nodes with some calculation nodes in between and ends in the final grade node. A single course may have multiple assessment models.

### Attainment

A task completable by a student during a course which can be graded. Attainments have a `days valid` value from the date of grading.

### Course code

A string identifier used for courses by Aalto University, e.g., CS-A1110. Not to be confused with "course ID," which refers to the integer primary key ID of a course in the Aalto Grades database.

# Avoid

The following terms should not be used.

### Points

For technical reasons there is no distinction between the concept of grades and the concept of points in Aalto Grades. Therefore, the term "point" should be avoided in favor of the more generic term "grade."

### Responsible teacher

As in "vastuuopettaja." Use the term "teacher in charge" instead.

### Student ID

This term is ambiguous because it can reasonably be interpreted as either the Aalto student number or the primary key ID of a user who happens to be a student in some context. When referring to the former, use the term "student number," when referring to the latter, use "user ID."
