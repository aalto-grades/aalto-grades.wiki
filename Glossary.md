### Course code

A string identifier used for courses by Aalto University, e.g., CS-A1110. Not to be confused with "course ID," which refers to the integer primary key ID of a course in the Aalto Grades database.

### Course part

A component of a course, all of which must be completed in order for a student to pass the course. The grade of a course part will remain valid for a set amount of time, so not all course parts need to be completed during a single course instance.

### Course task

A component of a course part which is used in calculating a student's grade for the course part the task belongs to.

### Final grade

A student's grade for the entire course to be exported to an external system.

### Grading model

A calculation model represented as a graph for producing the final grade of a particular course or the grade of a particular course part. A single course may have multiple grading models, but each course part can only have one grading model.

### A+ grade source

A construct which has points in A+. Either the full points of an A+ course, an A+ module, an A+ exercise, or an A+ difficulty level. 

# Avoid

The following terms should not be used.

### Points

For technical reasons there is no distinction between the concept of grades and the concept of points in Aalto Grades. Therefore, the term "point" should be avoided in favor of the more generic term "grade."

### Responsible teacher

As in "vastuuopettaja." Use the term "teacher in charge" instead.

### Student ID

This term is ambiguous because it can reasonably be interpreted as either the Aalto student number or the primary key ID of a user who happens to be a student in some context. When referring to the former, use the term "student number," when referring to the latter, use "user ID."
