###  Branches

- Master
  - Live in https://www.paoloumali.com
- Dev
  - practically duplicate of master
  - simplifies some workflows, hence existence
  - Live in https://pu-com-staging.herokuapp.com
- i*-someDescription (lets call this the issue branch)
  - Passing runs creates a commit to builds branch
- Builds
  - practically same as most recent /i/-branch
  - Branch for review apps
  - When test passes, auto merge to the trigger issue branch
  - Issue branch squash merges to Dev branch