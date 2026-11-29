## Exercise 1
(a) 3, 5, 7
 (b) Course: 4. UndergraduateStudent: 2, 6
  (c) It still removes 6 credits even if not enrolled. Add `alt` (or `opt` `[enrolled]`) around 4, 5, 6

## Exercise 2
```mermaid
sequenceDiagram
  participant service as EnrollmentService
  participant enrollment as Enrollment
  participant printer as Printer
  create participant enrollment
  service->>enrollment: new Enrollment(student, course)
  service-)printer: printConfirmation(enrollment)
```
 (a) Created later during the sequence
 (b) Solid line, open arrowhead (async)

## Exercise 3
```mermaid
sequenceDiagram
  participant service as EnrollmentService
  participant course as Course
  participant lab as LabSession
  service->>course: hasLab()
  course-->>service: hasLab?
  opt has lab
    service->>lab: reserveBench(student)
  end
```

## Exercise 4
```mermaid
sequenceDiagram
  actor User
  participant service as EnrollmentService
  participant course as Course
  participant waitlist as Waitlist
  User->>service: enroll(student, course)
  service->>course: hasSeatLeft()
  course-->>service: seatLeft?
  alt seat left
    service->>course: addStudent(student)
    service-->>User: "enrolled"
  else no seat left
    service->>waitlist: add(student)
    service-->>User: "waitlisted"
  end
```

## Exercise 5
```mermaid
sequenceDiagram
  participant transcript as Transcript
  participant enrollment as Enrollment
  loop each enrollment
    transcript->>enrollment: getGrade()
    enrollment-->>transcript: grade
    transcript->>enrollment: getCredits()
    enrollment-->>transcript: credits
  end
```

## Exercise 6
```mermaid
sequenceDiagram
  actor User
  participant service as EnrollmentService
  participant course as Course
  participant student as UndergraduateStudent
  User->>service: enroll(student, course)
  service->>course: getPrerequisite()
  course-->>service: prereq
  service->>student: hasPassed(prereq)
  student-->>service: passed?
  break not passed
    service-->>User: "missing prerequisite"
  end
  service->>course: isOpen()
  course-->>service: open?
```

## Exercise 7
```mermaid
sequenceDiagram
  participant grades as GradeService
  participant student as Student
  participant advisor as Advisor
  par send at the same time
    grades-)student: notify(grade)
  and
    grades-)advisor: notify(grade)
  end
```

## Exercise 8 Sentence from the requirements Fragment 

"For each course in the student's list, …" loop 
 "If the student asked for a printed timetable, also print it." Opt
 "The student pays the fees either by card or by bank transfer."  Alt 
 "If registration is closed, refuse and stop." Break 
 "Email the student and the advisor at the same time."  Par 

## Exercise 9
```mermaid
sequenceDiagram
  actor Registrar
  participant service as WaitlistService
  participant course as Course
  participant waitlist as Waitlist
  Registrar->>service: promote(course, waitlist)
  service->>course: hasSeatLeft()
  course-->>service: seatLeft?
  alt no seat left
    service-->>Registrar: undefined
  else seat left
    service->>waitlist: next()
    waitlist-->>service: next
    alt next is undefined
      service-->>Registrar: undefined
    else next exists
      service->>course: addStudent(next)
      service-->>Registrar: next
    end
  end
```

## Exercise 10
```typescript
  enrollAll(student: Student, courses: Course[]): number {
    let count = 0;
    for (const course of courses) {
      if (course.isOpen()) {
        const credits = course.getCredits();
        if (student.addCredits(credits)) count++;
      }
    }
    return count;
  }
```

## Exercise 11
 #  Line of the diagram  What is wrong : Correction 

| 1 | `service->>enrollment: new Enrollment(student, course)` | Missing `create participant enrollment` and `alt` block, add `create participant enrollment` inside `alt course is open`. 
| 2 | `service->>course: seats = seats - 1` Direct field update instead of method call, use `service->>course: addStudent(student)`. 

| 3 | `service-->>User: enrollment` Missing `undefined` when closed; `User` not `actor` ,use `actor User` and return `undefined` when closed. 

```mermaid
sequenceDiagram
  actor User
  participant service as EnrollmentService
  participant course as Course
  participant enrollment as Enrollment
  User->>service: enroll(student, course)
  service->>course: isOpen()
  course-->>service: open?
  alt course is open
    service->>course: addStudent(student)
    create participant enrollment
    service->>enrollment: new Enrollment(student, course)
    service-->>User: enrollment
  else course is closed
    service-->>User: undefined
  end
```