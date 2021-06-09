# pipelines phase 1 status

[Demo recording for phase 1 pipeline](https://github.com/cse110-sp21-group12/cse110-sp21-group12/blob/main/admin/cipipeline/demoRecording.mp4)

The pipeline at the moment consists of 2 separate actions:

### `docs.yml`
- triggers on push to the branch `development`
This action serves to generated jsDoc documentaion of the development branch. Developers branch off (in feature branches tagged by Github issues) and make pull requests to this branch. When the action is triggered, it does the following:
1. Checks out origin/development to get the latest version
2. Generates jsDocs in the `docs/` directory, taking in the files in the `source/` directory as input
3. Pushes the newly created docs to a separate public remote repo, where it will be hosted on Github pages
   - The separate public remote repo is essentaily "reset" everytime to make it sure it has the most recent iteration of documentation

### `lint.yml`
- triggers on push and pull request to ANY branch
This action serves to make lint/styles checks and automatically fix them. We are using eslint for linting and prettier for styling. `.eslint.json` and `.prettierrc.js` outlines our styling choices. When the action is triggered, it does the following: 
1. Checks out whatever branch triggered the event
2. runs eslint and prettier (using our configurations) in the source directory
3. If any errors are found, the action will try to correct them automatically and create a separate commit


### Diagram of pipeline
![picture of pipeline](https://github.com/cse110-sp21-group12/cse110-sp21-group12/blob/main/admin/cipipeline/phase1.drawio.png)


### Things to do
- We tried [codefactor.io](https://codefactor.io/) to get our code graded, but we are running into problems where it complains about our style that we defined in our prettier and eslint. Either we:
  -  try to configure codefactor with our own styling (not sure if possible)
  -  change our styling to match what codefactor likes (not ideal)
  -  look for other checkers (websites such as [codacy](https://codacy.com/)), possibly [codeclimate](https://codeclimate.com.)
- Implement some unit testing framework such as [jestjs.io](https://jestjs.io/)


# pipelines phase 2 status

[Demo recording for phase 2 pipeline](https://github.com/cse110-sp21-group12/cse110-sp21-group12/blob/main/admin/cipipeline/demoRecording2.mp4)

The pipeline at the moment consists of four separate jobs, contained within two separate Github Actions:

### `docs.yml`
- unchanged from phase 1

### `lint.yml`
- The action is called as it was previously
- the main linting functionality remains as it was
- `.eslintignore` now ignores tests and configs
- This file also includes functionality for running Jest and Jest-Puppeteer tests
  - The `package.json` has been updated appropriately (jest configs, scripts.test)
  - The Jest test is its own job
    - Runs tests from `sample.test.js` (may be changed later)
  - The Jest-Puppeteer test is its own job
    - Runs tests from `sampleP.test.js` (may be changed later)
    - This uses the configs in `jest-puppeteer.config.js`

### Pipeline logic
- The jest and jest-puppeteer tests are called whenever `lint.yml`'s job is run. Consult Phase 1 for more details.

# Final Pipeline status

We have 3 different workflows `docs.yml`, `testing.yml`, and `lint.yml`.
 - `docs.yml` - generates jsDocs documentation and pushes them to another public repo's github pages (as described in "Documentation and Conventions"). 
     - Only run on push to `main`
 - `testing.yml` - runs automated puppeteer tests on the github pages that is being deployed
     - Only run on push to `testing`
 - `lint.yml` - runs automated style and lint checkers (eslint and prettier) and auto-fixes errors in a separate automated commit 
     - Run on push to any branch (including issue-branches!)

Additionally we have [codefactor](https://www.codefactor.io/) analyzing our branches (`main`, `development`, and `testing`) separately for issues. 