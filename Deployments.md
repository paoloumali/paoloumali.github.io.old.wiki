###  Branches

- Master
  - Live in https://www.paoloumali.com
- Dev
  - Live in https://pu-com-staging.herokuapp.com
- i*-someDescription (lets call this the issue branch)
  - Passing runs creates a commit to builds branch
- Builds
  - Branch for review apps
  - When test passes, auto merge to the trigger issue branch
  - Issue branch squash merges to Dev branch