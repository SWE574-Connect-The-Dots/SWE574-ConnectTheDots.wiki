# Branch Policy

## Branching Model

```yaml
main -> production
develop -> development workspace
feature -> feature implementation workspace
```

## Naming Convention

feature/#2-feature-description

bugfix/#3-bug-description

refactor/#3-refactor-description

## Commit Convention

#issue_number add <clear description>

#issue_number fix <clear description>

## Branching Strategy

**Issue enhancement**

1. Open a GitHub issue from a specific template(feature, bugfix…)
2. Create new branch for the issue with correct naming convention
3. Implement code changes on newly created branch
4. After developer tests commit & push changes from local branch to remote
5. Open a pull request to develop branch with proposed changes, CI/CD will be triggered by this action
6. Every PR shall require 1 approval to be able to be merged
7. After getting an approval PR can be merged to develop and implementation branch shall be deleted

**Release preparation**

1. Create release tag with version naming conventions and push tag to remote
2. Label the latest commit on develop with release tag 
3. Create a new PR from latest state of develop to main branch
4. After getting at least 3 approvals changes can be merged on main
5. At this point PR can be merged and CI/CD action for production environment shall be automatically triggered

## Restrictions

- Main branch shall be protected, it shall require at least 3 approval for PR to be merged
- Develop branch shall be protected,  it shall require at least 1 approval for PR to be merged