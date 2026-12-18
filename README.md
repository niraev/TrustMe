# TrustMe

**Exam attendance with face recognition: an Android app (Java) that replaces the paper signature sheet.**
Graduation project, B.Sc. Computer Engineering, Atılım University.

> This repository documents the project. The original source code is not included.

## The problem

At university exams, attendance is taken on a paper sheet that every student signs. It is slow, easy to fake (one student can sign for another) and hard to check afterwards. During the pandemic it also meant passing one sheet and one pen through a whole room.

## What TrustMe does

The proctor's phone confirms each student's identity in three steps, so nobody touches a shared sheet and a signature can't be forged.

1. **Who should be here.** The proctor opens the exam session, and the app loads the list of students registered for that exam.
2. **Identity check.** The student is identified (for example, by student number) against the registration list.
3. **Face verification.** The camera captures the student's face, and a face recognition model checks that it matches the registered student.

Attendance is recorded only when all three steps pass, with no paper.

## How the model was built

- The face recognition model was trained and evaluated in **Jupyter Notebook**.
- Its accuracy was measured with a **confusion matrix** (correct matches and false accepts/rejects per class) before it was used in the app.

## Tech stack

| Area | Technology |
|---|---|
| Mobile app | Android, Java, Android Studio |
| Face recognition | Model trained and evaluated in Jupyter Notebook (Python) |
| Evaluation | Confusion matrix |
| Process | Waterfall SDLC: requirements → design → implementation → testing → delivery |

## What I learned

- Building an end-to-end product: requirements, design and delivery, not only code.
- Evaluating a model properly with a confusion matrix instead of trusting a single accuracy number.
- Designing for a real setting: an exam room with a proctor, a time limit and no tolerance for false rejections.

---

[Mert Tellioglu](https://github.com/niraev)
