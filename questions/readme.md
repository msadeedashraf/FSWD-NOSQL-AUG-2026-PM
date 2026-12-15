Section A – Insert Tasks
Task 0

Import the student_level2.json using the mongoimport
 or
Use the import in the Compas

Task 1

Insert one new student manually using insertOne().



Conditions:

must include studentId
must include skills array
must include address object
must include at least 2 course objects

Task 2

Insert two more students using insertMany().

```
db.students.insertMany([
{
        studentId: 107,
        name: "Mary Johnson",
        age: 20,
        department: "Data Science",

        skills: [
            "Python",
            "SQL",
            "Power BI"
        ],

        address: {
            city: "Toronto",
            province: "Ontario"
        },

        courses: [
            {
                code: "DST301",
                title: "Machine Learning",
                marks: 87
            },
            {
                code: "DST302",
                title: "Data Visualization",
                marks: 90
            }
        ],

        isActive: true
    },

    {
        studentId: 108,
        name: "Omar Hassan",
        age: 24,
        department: "Information Technology",

        skills: [
            "Linux",
            "Networking",
            "Cyber Security"
        ],

        address: {
            city: "Mississauga",
            province: "Ontario"
        },

        courses: [
            {
                code: "NET201",
                title: "Advanced Networking",
                marks: 79
            },
            {
                code: "SEC201",
                title: "Network Security",
                marks: 83
            }
        ],

        isActive: true
    }
])
```
Section B – Basic Query Tasks
Task 3

Show all students.

Task 4

Show only the name and department of all students.

db.students.find(
    {},
    {
        _id: 0,
        name: 1,
        department: 1
    }
)

Task 5

Find all active students.
db.students.find({
    isActive: true
})

Task 6

Find all students from Computer Science department.

db.students.find({
    department: "Computer Science"
})

Task 7

Find students whose age is greater than 20.

db.students.find({
    age: {
        $gt: 20
    }
})

Task 8

Find students living in Toronto.
db.students.find({
    "address.city": "Toronto"
})


Section C – Array and Nested Object Queries
Task 9

Find students who have SQL as a skill.
db.students.find({
    skills: "SQL"
})

Task 10

Find students who are taking a course with code DBM102.
db.students.find({
    "courses.code": "DBM102"
})

Task 11

Find students whose one of the course marks is greater than 90.

Task 12

Display only student name and city.

Section D – Update Tasks
Task 13

Update one student’s age.

Task 14

Add a new skill to Ali Khan using $push.

Task 15

Change the city of one student.

Task 16

Update isActive to false for one student.

Task 17

Increase marks of one course by 5 for a chosen student.

This one is where weak students break. Good. Let them wrestle with nested arrays a bit.

Section E – Delete Tasks
Task 18

Delete one student by studentId.

Task 19

Delete all inactive students.