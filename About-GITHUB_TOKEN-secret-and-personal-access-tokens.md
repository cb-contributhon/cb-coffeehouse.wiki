# About GITHUB_TOKEN secret and personal access tokens

We sometimes see **`GITHUB_TOKEN` secret** when using GitHub Actions (e.g., `github-token: ${{secrets.GITHUB_TOKEN}}`). Of course, it could be used in many ways. And also, there is another token which is **the personal access tokens (PATs)**.

This article focuses on describing the use of GITHUB_TOKEN secret in GitHub Actions. PATs will be described briefly.

## Two Tokens?
Actually, one is the secret and another is the token.
- **`GITHUB_TOKEN` secret**: This is **a secret in a repository**.
  - You can see this menu on `In a repository > Setting > Secrets`
- **Personal access token**: This is **an alternative to using passwords for authentication to GitHub** when using the GitHub API or the command line.
  - You can see this menu on `Profile image in the top right > Setting > Developer settings > Personal access tokens`

## Secrets
> To be described
### How to create 
###
###

## Personal access tokens
> To be described

- References (Unorganized)
   - https://github.com/marketplace/actions/build-and-push-docker-images
   - 
   - 
   - 
   - 
   - 