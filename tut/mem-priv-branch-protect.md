# DCL Member Privilidges and Branch Protections

DeepCellLineage (DCL) is a github organization with multiple repos. 

Organizations have membership settings and each repo has settings for collaborators and teams.

Suggestions on ways to set permissions to have low barriers to contributions are welcome.  

DCL has "Members" and "Outside Collaborators". We don't yet have "Teams". 

## DCL Members
- Have 'base permissions'
- 'base permissions' are set to 'Admin' 
    - Admin permissions allow members to clone, pull, push, and add new collaborators to all repositories
- Are able to create repos
- Cannot delete repos (tell Deena to delete a repo if need be)
- Can create teams

## Outside Collaborators
- Have permissions related to specific repo(s)
    - Must be added as a collaborator to each individual repo to have access to multiple repos
- For the Overview repo, all collaborators will be granted 'Write' permissions
    - 'Write' permissions allow collaborators to read, clone, commit, and push directly to the Overview repo and wiki (i.e. you don't have to fork or wait for a PR to be approved to make changes)  
    - Overview repo Collaborator 'Write' permissions should be given to anyone who is interested in contributing to the project
- For other repos, I prefer that people don't have direct push capabilities. 
- I would like a system where you submit a PR and ask someone to review it and give you feedback or accept it
- Collaborator 'Triage' permissions should be given to people who are involved in adding to specific repos and are willing to review pull requests

## Teams
- DCL is not that complicated (as of 6/20/2019) so, we don't yet need teams
- Teams are created to give a set of Members access to a set of related projects

## Branch Protection
- The 'master' branch of each repo is considered the base branch
- All PRs are made against the base (in our case master) branch
- In the mitolin repo, for the master branch...
    - Force pushing is disabled for everyone, except administrators 
    - No-one, except administrators, are allowed to delete this branch 
    - All developers should make commits to a branch they created
    - PRs must be reviewed and approved by 1 person before dev branches are merged with the master branch
    - Commits pushed to matching branches must have verified signatures


