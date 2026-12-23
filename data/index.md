---
path: "/"
title: "Course overview"
hidden: false
information_page: true
banner: true
sidebar_priority: 5000
---

## What?

Test-Driven Development (TDD) is an iterative programming technique where you first write a failing test, which describes what you want to achieve, and after that write production code to pass the test. The code is continually refactored to make the next change easier.

This course should help you get over the initial hurdle of getting started with TDD. After that you'll likely still make changes in too big steps and your tests could be better, but at least you're writing them. Getting good at TDD will require further 6-12 months of deliberate practice.


## Why?

**TDD saves time.** You'll waste no time finding out whether your code works, since the computer will check it for you in under a second. Since you'll be running your tests many times per minute, you'll find out immediately if your change broke something. You won't waste time debugging, because it will be faster to undo your most recent change and try again.

**TDD works as a design feedback mechanism**, to find out sooner if the design you've chosen inhibits change. Then you can evaluate other designs, until you find one that lets you keep making changes quickly in the long run. Produce better software faster.

**TDD teaches foundational skills that are increasingly valuable in the age of AI agents:** specifying precisely what the code should do, verifying that it actually does it, and working in small safe steps. [[1]](https://www.youtube.com/watch?v=EkH_uoybj8k)

[TDD Outcomes](https://tidyfirst.substack.com/p/tdd-outcomes) lists some things that you can expect from using TDD.

[How Test-Driven Development Works (And More!)](https://blog.jbrains.ca/permalink/how-test-driven-development-works-and-more) gives a more theoretical explanation on *why* TDD works than just "it works for me".

If you'd like to read academic papers, there's the 2020 research paper on [Why Research on Test-Driven Development is Inconclusive?](https://arxiv.org/pdf/2007.09863) (TLDR: most test subjects have <1 year experience).


## Who?

You are ready for this course if you have written at least a few small applications of over 1000 lines of code.

The basic version of this course (4 cr) requires good JavaScript and object-oriented programming skills.

The extended version of this course (4+1 cr) requires additionally some web development and database experience: you will need to implement a small full-stack web app. Relevant courses to that end are [Full Stack Open](https://fullstackopen.com/en/) (parts 0-5), [DevOps with Docker](https://devopswithdocker.com/) (parts 0-2), [Introduction to Databases](https://tikape.mooc.fi/) (Finnish only) or [any SQL tutorial](https://www.postgresql.org/docs/current/tutorial.html).


## How?

This course consists of [six exercises](/exercises) (or small projects) about using TDD, refactoring and writing tests. Exercise 5 (full-stack web app) is optional, but if you do it, you will get an extra study credit. For that purpose, this course is visible as two course units:

* [Test-Driven Development (4 cr)](https://studies.helsinki.fi/courses/course-unit/otm-fc27aa54-1060-41eb-8d3e-39ce8793cb61/TKT21040) - do just the basic exercises (#1-4, #6)
* [Test-Driven Development: Full Stack (1 cr)](https://studies.helsinki.fi/courses/course-unit/otm-790e3594-b2c8-402b-b928-6f4dd7d4e245/TKT21041) - do also the full-stack exercise (#5)

The exercises are in JavaScript, but for the exercises where you create a project from scratch, you may use any programming language of your choice. To do the basic exercises, you'll need [Node.js](https://nodejs.org/), [Git](https://git-scm.com/) and an IDE or text editor (e.g. [IntelliJ IDEA](https://www.jetbrains.com/idea/) or [VS Code](https://code.visualstudio.com/)). For the full-stack exercise, [Docker](https://www.docker.com/) would be useful. To submit the completed exercises, you'll need a [GitHub](https://github.com/) account and a screen recording software (e.g. [OBS Studio](https://obsproject.com/)).


## When?

This course will run from January until May 2026 (and presumably next year around the same time). There will be a Discord channel and study groups. See the [practicalities page](/practicalities) for details.

Of course, you can also use this course material for self-study whenever you want, even if the course is not active.

---

Proceed to [Practicalities](/practicalities) or [Exercises](/exercises)
