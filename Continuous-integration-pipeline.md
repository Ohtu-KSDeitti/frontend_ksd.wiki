We use automated tests in the project so that only working code is added to production. This is done with GitHub actions workflow. When team members is ready with their code they first check the code manually. When the local tests have passed the team member commits the code with this workflow:

<ul>
<li>git checkout main</li>
<li>git pull</li>
<li>git checkout <new_branch_name></li>
<li>git merge main</li>
<li>git push -u origin <new_branch_name></li>
</ul>

After git push the team member creates a pull request and waits for someone else to check the code before merging to master.

The automated tests are:
    Code quality checked with ESlint
        Front End: Airbnb
        Back End: Google
    Front End tested with: Cypress, Jest
    Back End: Jest

The test results can be seen with completion badges from the ReadME.md.



