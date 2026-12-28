# University Exam Management System

An Oracle SQL and PL/SQL project that handles exam registration, grading, academic warnings and auditing inside the database. University Advanced Database project, submitted by a team of six.

## My role

I wrote the implementation: the schema, triggers, functions, procedures and tests.

## Features

- **Registration checks:** a trigger rejects a student who hasn't passed the prerequisite course.
- **Grading and GPA:** functions calculate exam grades and a GPA weighted by credit hours.
- **Warnings and suspension:** procedures issue academic warnings and suspend students based on them.
- **Audit trail:** triggers log registration inserts and deletes.
- **Grade protection:** a trigger rejects unauthorized grade updates.
- **Reports:** course performance and exam schedules.
- **Transactions:** a batch of grade updates rolls back if any update fails.
- **Locking demo:** two sessions show a blocked insert, how to monitor it and how to release it.

## Run it

You need Oracle 12c or newer and SQL Developer. Use a fresh pluggable database.

`university_exam_management.sql` is divided into marked sections. Run each one separately as the user named in its header, not the whole file at once. Test sections include the expected results.

The passwords in the script are for local demos only.

## Author

Ussef Emad Hamdy, Computer Science (Data Science), Helwan National University
