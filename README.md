# Hosting a Resume Website Using Markdown, Jekyll, and GitHub Pages

## Purpose

This guide explains how to publish a resume as a simple website. The site uses Markdown, the Jekyll static site generator, Git version control, and GitHub Pages hosting.

The guide is written for readers who have basic computer skills but little experience with tools used by software developers. The reader may know how to open folders, edit files, and run simple commands, but may not know how Git or static site generators work.

This guide shows each step needed to create and publish the website. It also explains ideas from Andrew Etter’s book *Modern Technical Writing*. Etter explains that modern documentation should be written using lightweight markup languages, stored with source code, and published automatically using tools.

By the end of this guide, the reader will understand how to:

* Write a resume using Markdown
* Store the project in a Git repository
* Use Jekyll to build a static website
* Publish the site using GitHub Pages

These steps show a modern workflow used for technical documentation and software projects.

---

## Prerequisites

Before starting, make sure the following tools and resources are available.

You will need:

* A computer with internet access
* A GitHub account
* Git installed on your computer
* Ruby installed on your computer
* Jekyll installed through Ruby
* A text editor that can edit Markdown files, such as Visual Studio Code

You should also know how to:

* open folders
* run basic commands in a terminal
* create and edit text files

You should also have a resume prepared, or be ready to write one in Markdown.

These tools are used because they support modern documentation workflows. Etter explains that documentation should be written using tools that are simple, portable, and easy to automate.

---

## Instructions

### Step 1 — Write the resume in Markdown

Create a new file named `resume.md`.

Write your resume using Markdown. Markdown is a lightweight markup language. It allows writers to add structure to plain text documents.

For example, the `#` symbol creates a heading. Lists can be created using dashes.

Example:

```
# Your Name

## Experience
Job description here

## Education
School information here
```

Andrew Etter explains that modern documentation should use lightweight markup languages such as Markdown. Markdown files are easy to read, easy to edit, and work well with development tools.

Writing the resume in Markdown allows it to be stored with the website source files and converted into HTML automatically.

---

### Step 2 — Create a project folder

Create a folder that will contain the website project.

This folder will store:

* the resume file
* the website files
* configuration files for Jekyll

Organizing files inside a project folder makes it easier to manage the project.

Modern technical documentation is often stored with the project that it describes. This idea is also explained by Etter in *Modern Technical Writing*.

---

### Step 3 — Create a Git repository

Open a terminal and navigate to the project folder.

Initialize a Git repository by running:

```
git init
```

Add the files to the repository:

```
git add .
```

Create the first commit:

```
git commit -m "Initial project commit"
```

Git is a distributed version control system. It tracks changes made to files over time.

Andrew Etter recommends storing documentation inside version control systems. This allows documentation to change together with the project files.

---

### Step 4 — Create a Jekyll website

Create a new Jekyll website inside the project.

Run the following command:

```
jekyll new resume-site
```

This command generates a basic website structure. The structure includes layout files, configuration files, and folders for content.

Jekyll is a static site generator. Static site generators convert Markdown files into HTML pages.

Etter explains that static site generators make documentation easier to publish. They remove the need for complex web servers or databases.

---

### Step 5 — Add the resume to the website

Move the `resume.md` file into the Jekyll project directory.

When Jekyll builds the site, it reads Markdown files and converts them into HTML pages.

This step connects the documentation with the website project.

Storing documentation with the project is an important principle from *Modern Technical Writing*. It helps teams keep documentation organized and up to date.

---

### Step 6 — Run the website locally

Start the local development server.

Run the following command:

```
bundle exec jekyll serve
```

This command builds the site and starts a local server.

Open the address shown in the terminal. It usually looks like:

```
http://localhost:4000
```

The website will now appear in your browser.

Testing the website locally allows you to confirm that the layout, links, and formatting work correctly.

---

### Step 7 — Upload the project to GitHub

Create a new repository on GitHub.

After creating the repository, connect the local project to the remote repository.

Run the following commands:

```
git remote add origin <repository-url>
git push -u origin main
```

These commands upload the project files to GitHub.

Publishing documentation through repositories is another idea described in Etter’s book. Documentation can be stored, shared, and updated through version control systems.

---

### Step 8 — Enable GitHub Pages

Open the repository on GitHub.

Go to the repository settings.

Find the **Pages** section.

Enable GitHub Pages and select the branch that contains the website files.

GitHub will build the website automatically and publish it online.

Automated publishing is an important idea from *Modern Technical Writing*. It allows documentation to be published directly from source files without manual work.

---

### Step 9 — View the published website

After GitHub Pages finishes building the site, open the website link provided by GitHub.

The resume should now appear as a web page.

The final workflow now includes the following steps:

* Writing documentation using Markdown
* Storing files in version control
* Generating a static website
* Publishing the site online

This workflow reflects modern technical documentation practices described by Andrew Etter.

---

## Further Resources

The following resources provide more information about the tools used in this project.

Markdown Guide
https://www.markdownguide.org

Jekyll Documentation
https://jekyllrb.com/docs

Git Documentation
https://git-scm.com/docs

GitHub Pages Documentation
https://docs.github.com/pages

These resources explain how the tools work and provide examples that can help readers learn more.

---

## FAQ

### Why use Markdown instead of writing raw HTML?

Markdown is easier to read and write than HTML. It uses simple symbols to create headings, lists, and links.

Andrew Etter recommends lightweight markup languages because they make documentation easier to maintain. Markdown files are simple text files that work well with many tools.

---

### Why did my website not update after I changed the Markdown file?

Static site generators do not update pages automatically when files change.

The site must be rebuilt before the changes appear. When using Jekyll locally, running the server again will rebuild the site.

When using GitHub Pages, pushing updated files to the repository will trigger the site to rebuild.

---

## Credits

Author
Ahmed Abdelgalil

Course
COMP 2600 – Technical Communication in Computer Science

Peer Review Contributors
Students from the in-class peer review session

Third-Party Software

Jekyll Static Site Generator
https://jekyllrb.com

Git Version Control System
https://git-scm.com

GitHub Pages Hosting
https://pages.github.com