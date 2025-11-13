## Core Branch

| Branch Type         | Convention         | Purpose                                                                       | Example   |
| ------------------- | ------------------ | ----------------------------------------------------------------------------- | --------- |
| **Main/Production** | `main` or `master` | The stable, production-ready code. **Never** commit directly to this branch.  | `main`    |

## Feature & Fix Branches

These are temporary branches which are eventually merged into main and are deleted after they've been merged.
### **1. General Format**

Use this structure: **`<type>/<short-description-or-id>`**
- **Separate words** with **hyphens** (`-`).
- Keep the **description concise** (3-5 words).
- Use **lowercase** only.
### **2. Recommended Types**

|Type|When to Use It|Example|
|---|---|---|
|`feat`|For new features or adding functionality.|`feat/user-auth-setup`|
|`fix`|For bug fixes or issues found in development or production.|`fix/login-page-typo`|
|`docs`|For changes to documentation (e.g., README, technical docs).|`docs/update-install-guide`|
|`chore`|For routine maintenance, refactoring without logic changes, build updates, or dependency upgrades.|`chore/update-react-deps`|
|`refactor`|For restructuring code without changing its external behavior.|`refactor/split-api-routes`|
|`hotfix`|For urgent, direct fixes to the `main` or `master` branch.|`hotfix/critical-security-patch`|

## Integrating Ticket IDs

Preface the description with the issue ID from Github Projects. This makes tracking your work much easier.

**Format:** **`<type>/<ID>-<short-description>`**

**Example:**
- `feat/UNI-45-create-sidebar-component`
- `fix/UNI-12-fix-missing-footer-link`

## PR naming guidelines
The format to follow is : `Type of issue : Small summary`

Ex.: `Fix : Wrong color shown on Account screen`