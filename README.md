# SPOT: Study Plan Organizing Tool

A Windows desktop app in C++ for planning a university degree. You lay out your courses over five years, and SPOT
checks the plan against the rules of your major: prerequisites, credits, required courses and the semesters in which
each course is offered.

We built it as a team of four for the course Fundamentals of Computer Programming (CIE 202, Fall 2020) at Zewail City.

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
- **See problems in the plan:** critical issues turn a course red, moderate ones turn it yellow.
- **Double majors, minors and concentrations** can be added to the plan and are checked too.
- **Track progress:** mark courses as done, in progress or pending, enter grades and calculate the GPA.
- **View filters** by year, semester or course type, plus notes, and saving and loading plans.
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

![Class diagram](ClassDiagram1.jpg)

- **`Registrar`** is the main controller. It owns the window, the study plan and the rules, and runs the main loop.
- **`Action`** is the base class for everything the user can do. Each button has its own class, such as
  `ActionAddCourse`, `ActionReorderCourses` or `ActionCheck`.
- **`StudyPlan`** holds five `AcademicYear` objects, which hold the `Course` objects. All three inherit from
  `Drawable` and draw themselves.
- **`Rules`** stores the catalog, the course offerings and the requirements of the major, loaded from `SPOT/Files`.
- **`GUI`** handles the drawing and the input, using the CMU graphics library.

| Folder | Contents |
|---|---|
| `SPOT/Actions` | One class per user action |
| `SPOT/Courses` | The course classes |
| `SPOT/StudyPlan` | The plan, the academic years and the checks |
| `SPOT/GUI` | The interface, the icons and the CMU graphics library |
| `SPOT/Files` | The catalog, course offerings, requirements and sample plans |

## Known limitations

- **Data files are only found in an x64 Debug build**, because the path is derived from the length of
  `x64\Debug\SPOT.exe`.
- **Plans must be in a folder called `Files` and named like `CIE-StudyPlan.txt`**, because SPOT reads the major from
  the file path.
- **Saved plans contain only the courses.** Status and grades are lost.
- **Typing in a major always shows "Error undefined major"**, even when its rules were loaded.
- **Choose a major or load a plan before you click Check.** Otherwise the required credits are random numbers.
- **The window has a fixed width of 1,920 pixels.**

## Team

This is my fork of our [team repository](https://github.com/RamyMohsen/Geeks). My commits are under my old GitHub
account, `3bgawad`. I worked on the interface, including the year and semester layout, drag-and-drop reordering and
the issue colors, and on the double major support.

My teammates: [RamyMohsen](https://github.com/RamyMohsen), [gassaad](https://github.com/gassaad) and
[Mostafa-Khaled](https://github.com/Mostafa-Khaled).

The CMU graphics library and the JPEG library in `SPOT/GUI/CMUgraphicsLib` are third-party code.
