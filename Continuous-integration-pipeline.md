We use automated tests in the project so that only working code is added to production. This is done with GitHub actions workflow. When team members is ready with their code they first check the code manually. When the local tests have passed the team member commits the code with this workflow:
git checkout main
git pull
git checkout <new_branch_name>
git merge main
git push -u origin <new_branch_name>