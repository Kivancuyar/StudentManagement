```mermaid
classDiagram
    class Student {
        -int studentId
        -string name
        -int age
        -string department
        -string enrolledCourse
        +Student(int studentId, string name, int age, string department)
        +EnrollCourse(string courseName) void
        +Study() void
        +DisplayInfo() void
    }
```
## Test Case TC_001 – Student Course Enrollment

**Objective:** Verify that a student can successfully enroll in a course.

**Test Steps:**
1. Create a Student object named Ali.
2. Enroll the student in Mathematics.
3. Check the enrolled course using GetEnrolledCourse().
4. Compare the actual result with the expected result.

**Expected Result:** Mathematics

**Pass Criteria:** The actual course matches Mathematics.

**Fail Criteria:** The actual course does not match Mathematics.

**Test Status:** Fill in PASS or FAIL after running the test.
