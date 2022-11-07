Problem: It looks like my work account has been popping up as a contributor, which doesnt make sense since that account wouldn't have access to these repos.

Solution: Github finds contributors based on the email from the git config.

> Git (in a git repository) identifies authors and committers by email address. Github users can associate email addresses with their accounts. When a user's set of email addresses is found in the commit history of a github repo, github marks that user as a contributor.

[source](https://opensource.stackexchange.com/questions/10106/what-is-the-difference-between-contributor-member-and-collaborator)

**Make sure to set local git config user for proper contributor.**