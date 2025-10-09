# Checklist for Reviewers

- [ ] At least one teammate has reviewed this PR.  
- [ ] Read entire diff and commit messages.  
- [ ] Comment on design and implementation (bugs, edge cases, integration).  
- [ ] Ask clarifying questions where behavior or intent is unclear.  
- [ ] Leave positive feedback for improvements or removals of hacks.  
- [ ] Use one-word prefixes for comments: **Important, Question, Nitpick, Praise**.   

---

### What to Look For

- **Design patterns**: are they appropriate and consistent with the codebase?  
- **API/contract changes**: backward compatibility and migration notes.  
- **Error handling** and edge cases.  
- **Performance** and scalability implications.  
- **Tests**: coverage, clarity, and meaningful assertions.  
- **Commit messages**: do they explain *why* (not just what)?  
- **Readability and maintainability** (naming, decomposition, comments).  
- **Security** and data validation where applicable.  

---

### How to Comment

- Prefix each comment with one of: **Important, Question, Nitpick, Praise**.  
- Focus on the code, not the author.  
- Give concrete suggestions or examples when recommending changes.  
- If you approve with reservations, explain remaining concerns.  

---

### Example Review Comments

- **Important**: potential race condition in `X` function when called concurrently — suggest adding mutex or making operation idempotent.  
- **Question**: what happens if the API returns `204`? Should we handle that explicitly?  
- **Nitpick**: consider renaming `foo` → `userCount` for clarity.  
- **Praise**: nice removal of the legacy workaround in module `Y`.  

---

### Outcome Expectations

- If nothing substantive to say on a tiny fix: reply **“LGTM”**.  
- For non-trivial PRs: provide at least one substantive comment (design, bug, test).  
- SMs ensure assigned reviewers respond promptly to avoid blocking teammates.  

# Commit Message Template (Conventional Commits)

<type>(<optional scope>): <short description>

## --- Commit Message Guidelines ---
### Subject line (above):
 - Use imperative mood (e.g., "add", "fix", "update", not "added" or "fixed")
 - Keep under 50 characters
 - Do not capitalize the first word
 - No period at the end

### Examples:
 - feat(auth): add JWT-based login
 - fix(api): handle 204 responses correctly
 - docs(readme): update installation instructions

### Body (optional, below):
 - Leave one blank line after subject
 - Wrap text at 72 characters
 - Explain the WHAT and WHY, not just HOW
 - Provide context, reasoning, trade-offs, or references

### Example:
 - Added new authentication system using JWT.
 - Tokens are generated and validated via middleware.
 - This helps protect routes and improves security.

### Footer (optional, below body):
 - Reference issues, tasks, or breaking changes
 - Format for issues: Closes #123, Related to #456
 - For breaking changes, include a line starting with "BREAKING CHANGE:"

 # Agree on a communication protocol for handling complex merges or potential conflicts.
 - The person having making the pull request talks to the previous person and his reviewer to solve the merge conflicts.

 # Create branch naming conventions (e.g., feature/feature-name, bugfix/issue-number, etc.).
 - we do it how they suggest
 - also this: https://developer.android.com/kotlin/style-guide

 # Decide on the time and place of your regular Stand-Up meetings; these meetings are crucial to keeping the team on track.
 - Stand-up meetings(15 min - 30 min): Monday and Thursday at 21.00
 - On Thursday we talk mostly about what the Scrum Master is going to say 
 - Wednesday(3hrs): Work together 
> * Every teammate demonstrates their feature for the current sprint
> * Every teammate confirms that they were able to implement their task and indicate if they need help for finishing their task
> * We collectively review our performance by filling out the team retrospective
> * We collectively brainstorm tasks for the next sprint
> * We all assign each other collective tasks 
> * We all ensure that our task will be PR review by a teammate and that we have a task to PR review
> * We use the remaining time to continue working on the current sprint. 

 # Each member should have a clear time budget for working on the project (see [this example](https://github.com/swent-epfl/public/tree/main/project/README.md#m1-and-m2)); discuss any exceptions.
 - 17 hrs of work - including all meetings - 12 hrs of independent work coding

 # Planning for SM and PO roles weekly
 ### We plan the first 7 weeks 
  *  Week 4 Meeting: SM - Stefan, PO - Julien
  *  Week 5 Meeting: SM - Bianca, PO - Asli
  *  Week 6 Meeting: SM - Corentin, PO - Clemens,
  *  Week 7 Meeting: SM - Marc, PO - Bianca
  *  Week 8 Meeting: SM - Julien, PO - Stefan
  *  Week 9 Meeting: SM - Asli, PO - Corentin,
  *  Week 10 Meeting: SM - Clemens, PO - Marc 
