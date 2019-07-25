### Step 1
[Configure a remote/upstream reference](https://help.github.com/en/articles/configuring-a-remote-for-a-fork):

`git remote add upstream git@github.com:h5bp/Front-end-Developer-Interview-Questions.git`

### Step 2
Installed all dependencies:

`npm i`

### Step 3
Run deployment script:

`npm run deploy`

These steps will trigger the build script and commit only the distribution files under `_site`, then deploy to `gh-pages`. GitHub listens to that branch and auto-deploys to https://h5bp.github.io/Front-end-Developer-Interview-Questions/. No further action required.

**Note**: You can only deploy changes to the `gh-pages` branch through this method if you have push rights/access
