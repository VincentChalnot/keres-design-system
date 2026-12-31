# Releasing `@vchalnot/keres-design-system`

Publishing is automatic: when `main` receives a version of `package.json` that is not on npm yet,
`.github/workflows/publish.yaml` builds it, publishes it through npm Trusted Publishing (OIDC, no token) and tags the
commit `vX.Y.Z`. There is nothing to run locally and no tag to push. A push that keeps the version publishes nothing.

1. In the branch that changes the design system, add the user-visible changes to `CHANGELOG.md` under
   `## X.Y.Z - date` (bullets for added / changed / removed classes; a removed or renamed class is a **breaking** change,
   so a minor bump while `0.x`). CI refuses to publish a version the changelog does not describe.
2. Bump the version: `npm version patch|minor|major --no-git-tag-version` (`package.json` + lock), and commit.
3. Merge into `main` and watch the run in the Actions tab. The tarball must list `dist/keres.css` and
   `dist/keres.min.css`, which are not in git (`prepack` builds them).
4. In the platform: `docker compose exec node npm install @vchalnot/keres-design-system@^X.Y.Z`, then
   `npm run build`, `npm run check:front`, `npm run type-check`; commit `package.json` + `package-lock.json`
   (when a major version of Tailwind changes, install it in the same command, see the changelog;
   copy new files of `styleguide/fonts` to `public/fonts` if the DS ships fonts).
5. In a site that uses the compiled sheet: take `dist/keres.min.css` of the new version.

## If CI fails
Nothing was published unless the publish step succeeded. Fix the problem on `main`: the next push tries again. If only the
tag is missing, re-run the workflow. **Never reuse a version that reached npm** (npm refuses it anyway): bump to the next
patch instead.

## Trusted Publisher caveat
The Trusted Publisher (repo `VincentChalnot/keres-design-system`, workflow `publish.yaml`, no environment) stays
"pending validation" on npmjs.com until the first successful CI publish. The workflow file name, the repository URL in
`package.json` (`git+https://github.com/VincentChalnot/keres-design-system.git`) and the package name must stay exactly
as configured, otherwise the OIDC publish is rejected (E404/E403).
