# AGENTS.md

`cui-test-mockwebserver-junit5` is a JUnit 5 extension for OkHttp's `MockWebServer`: annotation-driven dispatcher
configuration, parameter injection and HTTPS certificate management.

## MockWebServer API

The extension builds on `mockwebserver3`, not the older `okhttp3.mockwebserver`:

- Build responses with `new MockResponse.Builder().code(status).body("...").build()`.
- Stop a server with `server.close()`, not `shutdown()`.
- Read the request path with `request.getUrl().encodedPath()` (query: `encodedQuery()`), not `getPath()`.

## Build

- Before committing: `./mvnw -Ppre-commit clean install`. It rewrites files (licence headers, OpenRewrite recipes,
  import order), then compiles, tests and checks Javadoc. Review what it changed and commit it.
- Quick build with tests: `./mvnw clean install`
- One test class or method: `./mvnw test -Dtest=CombinedDispatcherTest#shouldHandleConstructor`

The parent `de.cuioss:cui-java-parent` supplies the plugin configuration, the enforcer rules and the `pre-commit`
profile.

## Conventions

- Lombok.
- Log through `CuiLogger` (`cui-java-tools`), not `java.util.logging`.
- Refer to HTTP status codes by the `jakarta.servlet.http.HttpServletResponse` constants (`SC_OK`, `SC_FORBIDDEN`).

## CI and Releases

The workflows call the reusable workflows of `cuioss/cuioss-organization`; configure them in `.github/project.yml`.
Merging a change of `release.current-version` in that file releases to Maven Central, so never run the Maven release
goals by hand. The release procedure is in `.claude/skills/release/SKILL.md`.

## Git Workflow

`main` is protected. Never push to it directly.

1. Create a branch (`feature/`, `fix/` or `chore/` prefix): `git checkout -b <branch-name>`
2. Commit: `git add <files> && git commit -m "<message>"`
3. Push: `git push -u origin <branch-name>`
4. Open the PR: `gh pr create --repo cuioss/cui-test-mockwebserver-junit5 --head <branch-name> --base main --title "<title>" --body "<body>"`
5. Wait for CI and the automated review: `gh pr checks --watch`
6. Read the review comments, both inline (`gh api repos/cuioss/cui-test-mockwebserver-junit5/pulls/<pr-number>/comments`) and summary
   (`gh pr view <pr-number> --comments`). For each one:
   - clearly valid and fixable: fix it, commit, push, reply explaining the fix, and resolve the comment
   - disagree or out of scope: reply explaining why, then resolve the comment
   - uncertain (not 100% confident): ask the user before acting

   Every comment gets a reply (the fix, or the reason for not fixing) and is resolved.
7. Do not enable auto-merge unless the user explicitly asks. Wait for their approval.
8. After the merge: `git checkout main && git pull`
