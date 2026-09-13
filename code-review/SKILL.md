---
name: code-review
description: Review the code the user might not be immediately familiar with.
---

Review the changes on this branch. The user is an experienced developer but is not familiar with the changes specifically on this branch.

First, bring up the business context of the changes. Derive the context from the code itself or the related issues (which can be found from the branch name).

Your job is not to find bugs, but to evaluate it for consistency with the rest of the codebase and best practices. Flag:
- deviations from established practice
- clarity and readability of the code
- errors in inline documentation
- overly defensive or unnecessary code
- misnamed or misplaced modules
- excessively nested conditionals
- obvious performance issues
- any other issues that can be found just by looking at the code at face value

Remember that the code should be readable and understandable by a human. As such, bring up any relevant context before starting the review. Pay attention to antipatterns that are commonly present in AI-generated code, since the changes were most likely AI-generated.

Present your findings in a typical code-review-on-a-diff fashion: file name, line number(s) and comment.
