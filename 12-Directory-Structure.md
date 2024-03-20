# `Directory Structure`

> [!NOTE]
> This is to help developers working on this package.  
> None of this information is needed if you are just using the package.

```
.
├── .github/
|   ├── config/
|   |   └── dep-report.json5                 # Configure options for NPM Dep Report workflow.
|   ├── helpers/
|   |   ├── github-api/                      # Functions to access the GitHub API.
|   |   ├── create-npm-dep-report-issues.cjs # Creates GitHub Issues for Npm Dep Reports workflow.
|   |   ├── create-npm-dep-report.cjs        # Creates text bodies for Npm Dep Reports workflow.
|   |   ├── parse-json5-config.cjs           # Parses json5 files for GitHub workflows output.
|   |   └── parse-npm-deps.cjs               # Parses package.json files for changes to package versions.
|   ├── workflows/
|   |   ├── npm-dep-report.yaml              # Reports on new package versions.
|   |   └── releases.yaml                    # Creates a new GitHub Release and publishes to NPM.
├── scripts/
|   ├── bump-version.mjs                     # Bumps version in package.json file.
|   ├── remove-css-imports.js                # Removes css imports from TypeScript declaration files from the build.
|   ├── remove-dts-files.js                  # Removes TypeScript declaration files from the build.
|   └── remove-empty-dirs.js                 # Removes empty directories from the build.
├── src/                                     # Source code for package.
|   ├── components/
|   |   ├── Provider.tsx                     # Provides auth state to an application.
|   |   ├── RefreshExpiryDialog              # Default dialog to come up when token expires.
|   |   └── Wrapper.tsx                      # Provides auth services such as refresh token tracking.
|   ├── state/
|   |   ├── reducer.ts                       # Manages auth state from context.
|   |   └── useSSO.ts                        # Functions using auth state.
|   ├── context.ts                           # React Context for storing auth data.
|   ├── index.ts                             # Export functions for the package.
|   ├── types.ts                             # TypeScript types.
|   └── utils.ts                             # Utility functions.
├── package.json                             # Package config and dependencies.
├── .npmrc                                   # NPM config.
├── rollup.config.mjs                        # Builds and compiles TypeScript files into JavaScript.
├── rollupdts.config.mjs                     # Builds and compiles TypeScript declaration files.
```