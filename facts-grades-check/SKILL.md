---
name: "facts-grades-check"
description: "Pull each child's missing and low-scoring homework and tests from FACTS Family Portal (formerly RenWeb) in the parent's Chrome, listed by student and subject."
---

# FACTS grades check

Use this when a parent asks what homework or tests their kids are missing, need to redo, or scored low on, and their school uses FACTS Family Portal (formerly RenWeb).

## Before you start

1. **Use Claude in Chrome** (load the chrome-browser skill first). Work only in tabs you open yourself.
2. **Get the district code.** It's in the school's FACTS emails or newsletters, for example `lansing-dio`. If you don't know it, ask the parent or search their email for "FACTS district code".
3. **Never type passwords.** If FACTS shows a login page, leave your tab on it. Ask the parent to sign in there, then continue when they say they're in. A sign-in in the parent's own tab may not carry over to yours.
4. Use the default threshold for "low" (under 70%) unless the parent gives another. If the parent names specific kids, check only those.

## Reading the gradebook

- Go straight to `https://<district-code>.client.factsmgt.com/pwr/student/grades.cfm`. Older links on `client.renweb.com` redirect there. A narrow window hides the menu, so don't hunt for it.
- Call `read_page` with `filter: interactive` to get three dropdowns: **Student**, **Select a Class**, and **Select a Term** (the current term is preselected).
- For each student, set the student dropdown with `form_input`, then read the page again, because each child has different classes and refs.
- For each class, set the class dropdown, wait about 2 seconds, then `get_page_text`. Batch these steps with `browser_batch`, about 8 classes per batch.
- Skip Homeroom, and any class that shows "No grades found".

## How to read each row

Each row has Assignment, Pts, Max, Avg, Status and Due.
- `Status = Missing` → **missing**.
- Avg below the threshold → **low score**. A row of 0/Max with Status Valid counts as low, and is often unsubmitted work.
- `Not yet graded` → skip. It is not missing.
- `Absent` → skip, but mention it if a class has several absences.
- The category tells you test or homework: Test, Quiz, or Tests/Projects is a test; Homework, Classwork, Practice, Participation, or Reading Logs is homework.

## Output

Put one heading per student, a bold subject line under it, and one bullet per assignment. Don't group by missing vs. low. Start with this key:

📝 test/quiz · 📚 homework/classwork · ❌ missing · 🔁 redo/low score

```
## <Student>
**<Subject>**
- 📚❌ <Assignment> (<due date>)
- 📝🔁 <Test>: <pts>/<max> (<percent>)
```

- Sort each subject's items oldest first.
- Under each heading, note "FACTS", the term, and today's date.
- Don't comment on the child. If nothing is missing or low, say so in one line.

## Printing

If the parent wants it printed, build an HTML page with one `<section>` per student, styled `break-after: page; break-inside: avoid`. Lay out the subjects in two columns (`column-count: 2`, with `break-inside: avoid` on each subject) so a long list fits on one page. Render it with headless Chrome (`--print-to-pdf --no-pdf-header-footer`), use the Noto Color Emoji font for the emoji, check that the page count equals the number of students, and send the PDF.

## Privacy

Grades are the family's private data. Don't save them to memory, and don't put them anywhere the parent didn't ask for.