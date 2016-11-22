## Instructions / Workflow for making a change in the data model

- First express the intended change as an issue at GitHub, for example "fix some typos in the schema and refactor the taxonomy tables":

  # open up the issue here, let us call that issue #6
  https://github.com/DINA-Web/collections-data-model-docker  

- Clone the repo locally and create a branch with same name as the GitHub issue you are working on

  git clone https://github.com/DINA-Web/collections-data-model-docker
  git checkout -b issue-6
  
- Express the change in a way that Liquibase can use (create a changeset)

- Push your branch to GitHub for peer review and acceptance