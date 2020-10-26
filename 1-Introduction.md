# Introduction
Did you ever found yourself in a situation where need to collect all notable changes while you've changed a lot of code over a dozen commits?
All this for updating your changelog manually? We did. And we got tired of it.

That's why we decided to improve our commits by being more strict when it comes to tagging, commit subjects and body. With those being standardized, this information can be used to automatically generate a changelog. All we do now, is executing the generator mannually, or invoke the generator in automation scripts like CI or git-hooks.

## Commit guidelines
As part of standarization, you could follow the guidelines below.
Adapt them so they'll fit you own needs.

 - Commit messages must have a subject line and may have body copy. These **must** be separated by a blank line.
 - The subject line must not exceed 50 characters.
 - The subject line should be capitalized and must not end in a period.
 - The subject line must be written in an imperative mood (Fix, not Fixed / Fixes etc.).
 - The body copy must be wrapped at 72 columns.
 - The body copy must only contain explanations as to what and why, never how. The latter belongs in documentation and implementation.

Subject Line Standard Terminology:
| First Word | Meaning                                              |
| ---------- | ---------------------------------------------------- |
| Add        | Create a capability e.g. feature, test, dependency.  |
| Cut        | Remove a capability e.g. feature, test, dependency.  |
| Fix        | Fix an issue e.g. bug, typo, accident, misstatement. |
| Bump       | Increase the version of something e.g. dependency.   |
| Make       | Change the build process, or tooling, or infra.      |
| Start      | Begin doing something; e.g. create a feature flag.   |
| Stop       | End doing something; e.g. remove a feature flag.     |
| Refactor   | A code change that MUST be just a refactoring.       |
| Reformat   | Refactor of formatting, e.g. omit whitespace.        |
| Optimize   | Refactor of performance, e.g. speed up code.         |
| Document   | Refactor of documentation, e.g. help files.          |

Subject lines must never contain (and / or start with) anything else.

Using this guidelines, our changelog becomes like the one in our repository. Click [here](https://github.com/DigiLive/gitChangelog/blob/main/CHANGELOG.md) to view it.