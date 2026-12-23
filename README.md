Assignment Title
Git Diff Practice with a Simple Python Project

Objective
Build a tiny Python program, version it with Git, and use git diff commands to explore changes at different stages of the repository.

Background / Context
You will create a small command‑line script that reads a text file and prints the number of lines it contains. Throughout development you will make incremental edits, stage selected changes, and compare revisions using git diff. This exercise reinforces the use of git diff with file arguments, the --staged flag, and comparison against HEAD.

Tasks / Requirements
Initialize a new Git repository in an empty folder.
Create a Python file line_counter.py that:
Accepts a filename as a command‑line argument.
Opens the file, counts its lines, and prints the count.
Add line_counter.py to the repository and commit with a message describing the initial version.
Create a text file sample.txt containing at least five lines of arbitrary text.
Modify line_counter.py to add a function print_file_content() that prints the file’s contents before the line count.
Do not stage this change.
Run git diff line_counter.py to view the unstaged modifications.
Stage only the new print_file_content() function using git add line_counter.py.
Execute git diff --staged line_counter.py to verify the staged diff.
Add a second modification: change the printed message from “Number of lines:” to “Total lines:”.
Leave this change unstaged.
Use git diff HEAD line_counter.py to compare the current working tree (both staged and unstaged changes) with the last commit.
Commit the staged changes with an appropriate message.
After the commit, run git diff HEAD to confirm there are no remaining differences.
Complete the steps in order, observing the output of each git diff command to understand what each variant displays.
