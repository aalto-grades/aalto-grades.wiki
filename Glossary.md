### Assessment model

A model for producing the final grade of a particular course consisting of a tree of attainments with specific formulas. A single course may have multiple assessment models.

### Attainment

A task completable by a student during a course which can be graded. Includes both gradable tasks which impact the final grade of a course, as well as the final course completion itself. Attainments are stored in a tree structure with the root of the tree being full course completion. Other attainments may include, for example, an exam, a project, a set of exercises, or more specific tasks such as exercise 1 and exercise 2 of an exam.

### Course code

A string identifier used for courses by Aalto University, e.g., CS-A1110. Not to be confused with "course ID," which refers to the integer primary key ID of a course in the Aalto Grades database.

### Formula

A function for calculating the grade of an attainment based on the grades of its subattainments. Aside from leaf attainments, attainments at any level may (and must) have formulas associated with them, not just the final grade.

# Avoid

The following terms should not be used.

### Points

For technical reasons there is no distinction between the concept of grades and the concept of points in Aalto Grades. Therefore, the term "point" should be avoided in favor of the more generic term "grade."

### Responsible teacher

As in "vastuuopettaja." Use the term "teacher in charge" instead.

### Student ID

This term is ambiguous because it can reasonably be interpreted as either the Aalto student number or the primary key ID of a user who happens to be a student in some context. When referring to the former, use the term "student number," when referring to the latter, use "user ID."