Lionel Meeting

Sugarizer Server is now an important part of a Sugarizer deployment
We're planning a deployment in 3 schools in France at the beginning of next year
Teachers are asking for a feature to handle classroom but the problem is that currently the dashboard mix all students
The idea is  to update dashboard to allow deployments to organize students by classroom


Tasks
- Get icon and DB from Lionel
- Setup environment and load DB
- Define classroom API, test cases
- add UI changes
- users module:
- - ability to filter students by journal date, name, etc
classroom module:
- - ability to CRUD classroom
- - ability to add multi-select students in classroom
- - ability to filter students by classroom
- - ability to easily access to journal for students in its classroom
- dashboard:
- - add a box showing count of classrooms with a link
- - Profile "teacher" that could see only students in its classroom [NOT SURE]
- - Testing dashboard


Conditions
- A student could be in a classroom or not
- A classroom is a name, a color (something like users) a creation/modification date