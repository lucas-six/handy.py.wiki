1. New repository.
2. `Settings`
    1. `General`
        1. Enable `Wikis` with `Restrict editing to collaborators only` enabled
        1. Enable `Issues`
        1. Enable `Projects`
    2. `Moderation options`
        1. Enable `Limit to users explicitly granted read or higher access` in `Code review limits
    3.  `Branches`
        1. Add a new rule in `Branch protection rules`.
            1. pattern: `main`
            1. Enable `Require a pull request before merging`
                1. Enable `Require approvals`
                1. Enable `Dismiss stale pull request approvals when new commits are pushed`
                1. Enable `Require linear history`
    4. `Tags`
        1. New rule for protected tags: `v*`
3. Create a branch for development, e.g. `develop`.