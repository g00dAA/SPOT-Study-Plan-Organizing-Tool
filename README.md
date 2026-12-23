# SPOT: Study Plan Organizing Tool

A Windows desktop app in C++ that helps students and academic advisors plan the way to graduation. You lay out your
courses over five years, try out changes, and check the plan against the rules of your major. SPOT finds missing
prerequisites, missing required courses, too many credits and courses that aren't offered in that semester.

We built it as a team of four for the course Fundamentals of Computer Programming (CIE 202, Fall 2020) at Zewail City,
as our first object-oriented application. The course gave us a [code framework](#what-we-started-from) to build on.

![A study plan in SPOT with two courses in red and one in yellow](docs/images/plan-with-issues.png)

*A plan with a mistake: CIE 202 was moved to a later semester. CIE 205 and CIE 206 turn red because they need it
first, and CIE 202 turns yellow because it isn't offered in spring.*

## Highlights

- **Edit the plan visually:** add, delete and replace courses, or drag and drop them between semesters.
- **Check the plan:** SPOT looks for
  - missing prerequisites and corequisites
  - missing university, track, major and concentration requirements
  - courses that aren't offered in the chosen semester
  - semesters with too few or too many credits (12 to 21 in fall and spring, up to 8 in summer)
- **See problems in the plan:** after a check, critical issues such as a missing prerequisite turn a course red, and
  moderate ones such as a course that isn't offered turn it yellow.
- **Get a full report:** it lists every problem by category, says when a semester needs an overload or underload
  petition, and is saved to `report.txt`.
- **Go beyond one major:** double majors, minors, concentrations and double concentrations are checked too.
- **Track progress:** mark courses as done, in progress or pending and enter grades. SPOT shows your GPA and your level,
  from freshman to senior.
- **Keep the overview:** each course type has its own color, and you can filter the view by year, semester or course
  type. You can also write notes, and save and load plans.
- **Real course data:** a catalog of 232 courses and the requirements of five majors (CIE, ENV, NANENG, REE and SPC),
  stored in text files.

![The check report lists each problem by category](docs/images/check-report.png)

## Build and run

SPOT needs Windows and Visual Studio 2019 or newer with the C++ desktop tools.

1. Open `SPOT.sln`. If Visual Studio offers to retarget the project, accept.
2. Select **Debug** and **x64**. In other configurations, the app won't find its images and data files.
3. Build and run.
4. Click **Load** and open `SPOT/Files/CIE-StudyPlan.txt` to try a complete sample plan, then click **Check**.

The project was made with Visual Studio 2019. For the screenshots, it was compiled with MinGW-w64 (GCC 13) in
December 2026; it hasn't been tested again in Visual Studio since 2021.

## How it works

Most features follow the same four steps:

1. **Read the input:** `GUI` turns a click into an action type, for example `ADD_CRS`.
2. **Create the action:** `Registrar` creates the matching object, for example `ActionAddCourse`.
3. **Execute it:** the action asks for the details it needs and changes the study plan.
4. **Redraw:** the plan draws its years, and each year draws its courses.

The main classes:

- **`Registrar`** is the main controller. It owns the window, the study plan and the rules, and runs the main loop.
- **`Action`** is the abstract base class for what the user can do. Most features have their own class with an
  `Execute()` function, such as `ActionReorderCourses` or `ActionCheck`.
- **`StudyPlan`** holds five `AcademicYear` objects, which hold the `Course` objects. All three inherit from
  `Drawable` and draw themselves. `StudyPlan` also contains the checks.
- **`Rules`** stores the catalog, the course offerings and the requirements of the major, loaded from `SPOT/Files`.
- **`GUI`** handles the drawing and the input, using the CMU graphics library.

| Folder | Contents |
|---|---|
| `SPOT/Actions` | One class per user action |
| `SPOT/Courses` | The course classes |
| `SPOT/StudyPlan` | The plan, the academic years and the checks |
| `SPOT/GUI` | The interface, the icons and the CMU graphics library |
| `SPOT/Files` | The catalog, course offerings, requirements and sample plans |

## What we started from

The course provided:

- **a code framework:** the basic classes in the diagram below, partly written, and the CMU graphics library
- **the file formats and data files**, such as the course catalog and the study plans of the majors

![Class diagram of the course's framework](ClassDiagram1.jpg)

*The framework's class diagram, from the course.*

We completed these classes and added the features: 12 more action classes, the file import and export, all the checks
and the report, the course offerings file, and the interface for the plan.

The assignment also listed optional extras that we didn't build: arrows between dependent courses, transferred or
exempted courses, and courses with alternative codes.

## Known limitations

- **The plan is only checked when you click Check.** The colors don't update after each change.
- **Data files are only found in an x64 Debug build**, because the path is derived from the length of
  `x64\Debug\SPOT.exe`.
- **Plans must be in a folder called `Files` and named like `CIE-StudyPlan.txt`**, because SPOT reads the major from
  the file path.
- **Saved plans contain only the courses.** Status and grades are lost, and all plans share one `Notes.txt`.
- **Typing in a major always shows "Error undefined major"**, even when its rules were loaded.
- **Choose a major or load a plan before you click Check.** Otherwise the required credits are random numbers.
- **The window has a fixed width of 1,920 pixels.**

## Team

This is my fork of our [team repository](https://github.com/RamyMohsen/Geeks). My commits are under my old GitHub
account, `3bgawad`. I worked on the interface, including the year and semester layout, drag-and-drop reordering and
the issue colors, and on the double major support.

My teammates: [RamyMohsen](https://github.com/RamyMohsen), [gassaad](https://github.com/gassaad) and
[Mostafa-Khaled](https://github.com/Mostafa-Khaled).

The code framework is by the CIE 202 course team. The CMU graphics library and the JPEG library in
`SPOT/GUI/CMUgraphicsLib` are third-party code.
