# Personal Task Manager

A task app I built with React to keep track of school, work and personal stuff.

**Try it here:** https://mer-mlpq.github.io/Personal-task-manager/

## What it does

- Add, edit and delete tasks
- Give each task a due date and a type (or make your own type)
- Star important tasks and check off finished ones
- Search by title or description
- Switch between All, Starred, Active and Completed
- Tasks are still there after you refresh the page

## Built with

React, JavaScript, CSS and Vite

## How the search and filters work

This was the hardest part for me. The app keeps one list of tasks. When you search or pick a filter, it goes through that list and only shows the tasks that match both. I don't keep a second filtered list, so there is nothing extra to update when a task changes.

## Run it yourself

```bash
git clone https://github.com/mer-mlpq/Personal-task-manager.git
cd Personal-task-manager
npm install
npm run dev
```

Then open the link it prints in the terminal.

## Good to know

Tasks are saved in your browser with localStorage. There is no account or database, so they won't show up on another device. Custom types also disappear from the dropdown after a refresh, but tasks that use them keep their type.
