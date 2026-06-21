# Privacy Policy

**Effective date:** June 21, 2026

## Overview

This privacy policy applies to the GitLab-connected GPT Action used by Black Porch Automation.

This Action connects to GitLab through OAuth so the GPT can help with approved automation tasks across selected GitLab projects.

## GitLab Access

This Action may request GitLab OAuth access using the following scopes:

- `api`
- `read_user`

The `api` scope may allow read and write access to GitLab API resources available to the authorized GitLab user. The `read_user` scope may allow read-only access to basic GitLab profile information such as username, public email, and full name.

## Approved Projects

This Action is intended to work only with the following approved GitLab project IDs:

- `83023595`
- `83023322`
- `135434602`
- `135434634`

Project ID `83023565` is not an approved target and is intentionally excluded from the Action schema.

## Information This Action May Access

Depending on the user’s request, this Action may access:

- GitLab profile information
- project metadata
- repository files and file paths
- commits
- branches
- tags
- issues
- merge requests
- pipelines
- jobs

## How Information Is Used

GitLab information is used only to complete user-requested automation tasks, including reading repository files, creating commits, managing branches or tags, creating or updating issues, creating or updating merge requests, and checking or triggering pipelines.

## Write Actions

When requested by the user and permitted by GitLab, this Action may create or update GitLab resources in approved projects. This may include repository files, commits, branches, tags, issues, merge requests, and pipelines.

## Data Storage

This Action does not intentionally store GitLab access tokens, repository contents, project data, or user profile data outside the systems needed to process the user’s request.

OAuth authorization is handled through ChatGPT and GitLab.

## Data Sharing

GitLab data accessed through this Action is not sold to advertisers.

GitLab data is not shared with third parties except as needed to complete the user-requested task through ChatGPT and GitLab.

## User Control

Users can revoke this Action’s GitLab access through GitLab’s authorized applications settings or through connected account controls in ChatGPT.

## Security

Access is limited by:

- the OAuth scopes granted by the user
- the user’s GitLab permissions
- the Action schema configured for approved projects

## Contact

For privacy questions, contact:

`YOUR_EMAIL_OR_BUSINESS_EMAIL_HERE`
