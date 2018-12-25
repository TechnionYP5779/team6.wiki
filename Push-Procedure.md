## Sprint 1:
### STEP A: Choose an Issue
1. Choose open issue.
2. Assign yourself (and if necessary, assign more team members).
3. Set milestone.
4. Set labels (recommended).

### STEP B: Work on the Issue
5. Perform `git pull` - to be in sync with the latest version of the project.

5.5. create a new branch `git branch "branch-name"` and start working on it with
`git checkout "branch-name"`.
6. Write the required code according to the issue.
7. Add unit tests (depending on the selected issue).
    - Use only "azzert" library (and not "Assert").
8. Add JavaDoc (depending on the selected issue): 
    - Non-tests classes should have a description in JavaDoc.
    - Tests classes should have a JavaDoc reference to the tested class.
    - Shortcut: `Alt`+`Shift`+`J`.
9. Increase code coverage as much as possible.
    - `Coverage As` -> `JUnit Test`.
10. Make sure there are no errors or warnings.
11. Make sure all tests run successfully in Eclipse:
    - `Run As` -> `JUnit Test`.
    - `Run As` -> `Maven test`.

### STEP C: Refactoring
12. Spartanize the code.
     - From the menu bar: Select `Spatanizer` and then the required action.
13. Clean the code.
     - From the menu bar: Select `Source` -> `Clean Up` and then the required action. 
14. Reformat the code.
    - Shortcut: `Ctrl`+`Shift`+`F`.
15. Make sure again that there are no errors/warnings and that all tests are passed (repeat steps 10-11).

### STEP D: Commit and Push for Review
17. Perform `git add` to the relevant files.
18. Perform `git commit -m "{message}"`, and reference to the issue you are working on using `issue #{number}`.
19. Perform `git push`.
20. Make a new pull request - merging your branch to the master branch
21. Label the pull request created as "Review".
22. Wait for the code maintainer to merge your branch to the master branch.
22.5. If the code maintainer found a problem with your pull request he'll inform you via comment.
22.5.5. Go through steps 5-22 again.

### STEP E: Close the Issue
23. If the work on the issue is complete:
     - Check whether you need to write a summary comment or add a screenshot.
     - Check whether you need code review.
     - Close the issue.

### what to do if your code doesnt fit the standards
please do not push code that doesnt fit our standards (refactoring and clean up). 
if you need to push an unfinished code as its needed for another matter,
create an interface to provide a conntract and push it insted, so others can work.
dont forget to document your inteface and make it readable.

## Sprint 0:
### STEP A: Choose an Issue
1. Choose open issue.
2. Assign yourself (and if necessary, assign more team members).
3. Set milestone.
4. Set labels (recommended).

### STEP B: Work on the Issue
5. Perform `git pull` - to be in sync with the latest version of the project.
6. Write the required code according to the issue.
7. Add unit tests (depending on the selected issue).
    - Use only "azzert" library (and not "Assert").
8. Add JavaDoc (depending on the selected issue): 
    - Non-tests classes should have a description in JavaDoc.
    - Tests classes should have a JavaDoc reference to the tested class.
    - Shortcut: `Alt`+`Shift`+`J`.
9. Increase code coverage as much as possible.
    - `Coverage As` -> `JUnit Test`.
10. Make sure there are no errors or warnings.
11. Make sure all tests run successfully in Eclipse:
    - `Run As` -> `JUnit Test`.
    - `Run As` -> `Maven test`.

### STEP C: Refactoring
12. Spartanize the code.
     - From the menu bar: Select `Spatanizer` and then the required action.
13. Clean the code.
     - From the menu bar: Select `Source` -> `Clean Up` and then the required action. 
14. Reformat the code.
    - Shortcut: `Ctrl`+`Shift`+`F`.
15. Make sure again that there are no errors/warnings and that all tests are passed (repeat steps 10-11).

### STEP D: Commit and Push
16. Perform `git pull` again to be in sync with the latest version of the project (and if necessary, fix merge issues).
17. Perform `git add` to the relevant files.
18. Perform `git commit -m "{message}"`, and reference to the issue you are working on using `issue #{number}`.
19. Perform `git push`.
20. Make sure Travis CI build successfully.

### STEP E: Close the Issue
21. If the work on the issue is complete:
     - Check whether you need to write a summary comment or add a screenshot.
     - Check whether you need code review.
     - Close the issue.

