# Contribution Guidelines

## Branching Strategy

* main → production-ready code
* develop → integration branch
* feature/* → new features
* bugfix/* → bug fixes
* hotfix/* → urgent production fixes

## Workflow

1. Create a branch from develop:
   git checkout develop
   git pull origin develop
   git checkout -b feature/feature-name

2. Commit changes using Conventional Commits:
   feat: add new feature

3. Push branch:
   git push origin feature/feature-name

4. Create Pull Request:
   feature/* → develop

5. Merge develop into main for releases

## Rules

* No direct push to main or develop
* All changes must go through Pull Requests
* At least one approval is required
* Keep commits clean and descriptive

## Commit Convention

* feat: new feature
* fix: bug fix
* refactor: code improvement
* docs: documentation
* test: testing
* chore: maintenance
