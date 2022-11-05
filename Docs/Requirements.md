## 1. Functional requirements

Noteworthy explanations..

- 

-


## 2. Non-functional product requirements

- Follow codestandard ...

- Be a SPA ...

- Code should follow Clean-code standard ...

- Should fetch results from API to automatically update betting-scores and results in db.

(In MVP-version this is done manually)!

## 3. Non-functional organizational requirements

- CI/CD should be implemented to secure continuous deployments. Deploying to staging when push/merge to API staging-branch and deploying to production when push/merge to main-branch.

- Hosting API should be done in Heroku.

- Authentication should be a separate service.

### 3.1 Version-control

- Conflicts should be fixed locally before merging.

#### 3.1.1 Branching strategy 

- Main-branch is used as "production-branch" and should always contain a working version of the source-code.

- Staging-branch is used as "preview-branch" and should always be the branch to merge to when ready to deploy in order to do end-to-end tests before merging the staging-branch to the main-branch for production.

- Feature branches, fixes and bug-fixex is checked out from the dev-branch. When feature is implemented the feature-branch is merged to dev-branch.

- When dev-branch is ready for staging a merge-request is made to staging-branch.

### 3.2 Codestandard

- Clean-code standards should be applied. E.g. one level of abstraction, do one thing, small functions, descriptive name, self-explainig code, comments don't make up for bad code.

- ESLint is used too secure formatting and no unused vars.

### 3.3 JSDocs

- Only used on public methods when needed to clarify something for co-developers.


## 4. Non-functional external requirements

### 4.1 Etical requirements

- No payments should be accepted/implemented.

- No encouragements to gamble with money should be presented to the user. Including ads.


### 4.2 Laws & Standards

- Users details(name, email etc) must be stored encrypted in db.

- Inform user that name and email is stored in database.

- User can delete its account and all user-information with it.

