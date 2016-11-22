> Basic Inspiration for workflow comes from ["GitHub Flow"](https://guides.github.com/introduction/flow/index.html)

- First express the intended change as an issue in GitHub, for example "fix some typos in the schema and refactor the taxonomy tables, this is important because of [put reasons here]":

```code
    # open up the issue here, let us call that issue #6
    https://github.com/DINA-Web/collections-data-model-docker   
```

- Clone the repo locally and create a branch with same name as the GitHub issue you are working on (if required)

```bash
    git clone https://github.com/DINA-Web/collections-data-model-docker 
    git checkout -b issue-6
```

- Using Liquibase, express the database schema change:
  + Express the change, a changeset,  in a specific changelog-file or in 'the changelog-file'
  + [Structure](http://www.liquibase.org/documentation/include.html) : You can have one or many changelog-files, they are referenced from a ‘master’-changelog-file.
  + A changeset should be very simple, should only do one thing (‘atomic’)
  + Update the schema, run 'liquibase update'.
  + Did your update work? Did it not work? If it did work, push your branch to GitHub.



- Push your branch to GitHub for peer review and acceptance