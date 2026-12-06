### Commit y PR

git status

git add .

git commit -m "describe commit"

git push

git push -u origin branch_name `cuando se hace por primera vez en una rama`

git status

### Merge working branch to main and Push main to Github

git add .

git commit -m "Describe the work done on rf"

git checkout main

git pull origin main

git merge 'branch_name'

git push origin main

### Actualizar main

git checkout main

git fetch origin

git pull origin main

### Actualizar main y merge con tu rama de trabajo

git checkout main `change to main branch`

git pull `bring most updated version online`

git checkout 'branch_name' `change to your branch`

git merge main `update your branch to continue working on most updated version`