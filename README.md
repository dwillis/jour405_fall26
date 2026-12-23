# JOUR405: Statistics for Journalists — Spring 2027

This is your personal repository for JOUR405 at the University of Maryland. You will use it to complete homework assignments, follow along with in-class activities, and build your final project. All of the work in this course uses **R** and **RStudio**. To get started, click the green "Use this template" button near the top right and choose "Create a new repository", then give it a relevant name like "jour405". Clone that repository to your computer using GitHub Desktop. Using your computer's Finder or File Explorer, double-click on the `jour405_fall26.Rproj` file to open RStudio.

## How the Week Works

We meet twice a week. See [SCHEDULE.md](SCHEDULE.md) for every week's activities, labs and homework.

- **Tuesday** introduces a concept. We work through an activity together and talk about how the idea shows up in journalism.
- **Thursday** is a lab. We briefly review Tuesday's concept and practice an R skill, then you apply the concept to new data. You start the lab in class and finish it by Monday at 11:59 p.m.
- **Outside work** is due most weeks: a short homework assignment, a project milestone or your cookbook entry.

## Repository Structure

It will help you to keep your files organized in the folders they are already in.

```
jour405_fall26/
├── activities/       <- Tuesday exercises we work through together
├── explainers/       <- Code walkthroughs for each activity
├── labs/             <- Thursday labs, started in class and graded
├── homework/         <- Outside work you complete on your own
├── midterm/          <- Practice midterm
├── extras/           <- Activities, labs and homework not on this semester's schedule
├── project/          <- Your final project files
├── SCHEDULE.md       <- What we do each week
├── cookbook.Rmd      <- Your personal reference guide, one entry a week
└── jour405_fall26.Rproj  <- Open this file in RStudio to start working
```

### `activities/`

These are R Markdown (`.Rmd`) files used during class. Each one walks through a statistical concept with real data, things like sampling, confidence intervals, hypothesis testing, correlation, regression and more. We will work on these together, and you'll save them and push them to GitHub.

### `explainers/`

Code walkthroughs for each activity. These explain what the R code is doing in plain language — not the statistical concepts, but how the functions and arguments work. Each file matches an activity by name (e.g., `CarThefts_Explainer.Rmd` goes with `CarThefts.Rmd`). Use these when you are stuck on what a piece of code does or want to review before doing homework. If you remember what you want to do but not which explainer showed it, start with `Function_Index.md`, which lists every R function and links to the explainer sections that use it.

### `labs/`

Thursday's lab assignments, numbered by week. Each starts with a short review of Tuesday's concept and an R skill, then asks you to apply what you learned to data you haven't seen. Labs are graded.

### `homework/`

Outside assignments, numbered by the week they're due. Homework builds on that week's activity and lab.

### `midterm/`

A practice midterm covering weeks 1 through 7. You can use your cookbook during the midterm.

### `extras/`

Activities, labs and homework that aren't on this semester's schedule. Your instructor may assign one as a substitute or make-up.

### `cookbook.Rmd`

Your personal reference guide. Each week, as part of your homework, you'll add one entry for that week's technique: the question you were answering, code that worked from your own lab or homework, what the result means, and a mistake to avoid. The file has instructions and an example at the top. You can use it as notes during the midterm, so it pays to keep it up to date.

### `project/`

Your final project lives here. See `suggested_projects.md` for example project ideas and scoping advice. You will use the statistical methods from class, such as regression, t-tests, correlation, z-scores, etc., to investigate a question using public data. The final project is due **Tuesday, May 18**. See [SCHEDULE.md](SCHEDULE.md) for the pitch, check-in and draft deadlines along the way.

## Submitting Work

When you finish a lab or homework assignment:

1. Save the `.Rmd` file.
2. Switch to GitHub Desktop to add, commit and push the file(s) you changed.
3. Submit the URL of that file on GitHub.com in ELMS.

## Resources

- [R for Data Science (2e)](https://r4ds.hadley.nz/) — if we had a textbook, this would be it
- [RStudio Cheatsheets](https://rstudio.github.io/cheatsheets/contributed-cheatsheets.html) — quick reference for common tasks
- [R Markdown Guide](https://rmarkdown.rstudio.com/lesson-1.html) — how `.Rmd` files work
