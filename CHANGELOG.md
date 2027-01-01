# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/bborbe/run to v1.13.4, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/bborbe/time to v1.27.34, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v1.9.15

- chore: update go module dependencies

## v1.9.14

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.35.0

## v1.9.13

- chore: update github.com/bborbe/errors to v1.7.1, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30

## v1.9.12

- chore: remove stale vulnerability ignore IDs that no longer apply (govulncheck, trivy)
- fix: install Trivy from a pinned, checksum-verified release tarball instead of the apt-repo route that needed the removed `apt-key` helper

## v1.9.11

- chore: update Go to 1.27.4 and github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.28

## v1.9.10

- chore: update github.com/bborbe/time to v1.27.26, github.com/onsi/ginkgo/v2 to v2.34.0

## v1.9.9

- chore: update github.com/bborbe/run to v1.11.10

## v1.9.8

- chore: update github.com/bborbe/errors to v1.6.6, github.com/bborbe/run to v1.11.9, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25

## v1.9.7

- chore: bump golang.org/x/net to v0.62.0 (CVE-2026-97045)

## v1.9.6

- chore: update github.com/bborbe/service to v1.11.1, github.com/bborbe/time to v1.27.18

## v1.9.5

- chore: update Go to 1.27.3 and github.com/bborbe/sentry to v1.10.5

## v1.9.4

- chore: update github.com/bborbe/service to v1.11.0, github.com/bborbe/time to v1.27.17

## v1.9.3

- chore: update github.com/bborbe/errors to v1.6.3, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.16, github.com/bborbe/time to v1.27.16, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0

## v1.9.2

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.
## v1.9.1

- chore: update Go to 1.27.2 and github.com/bborbe/run to v1.11.0, github.com/bborbe/sentry to v1.10.2, github.com/bborbe/service to v1.10.14, github.com/prometheus/client_golang to v1.25.0

## v1.9.0

- feat: add .reviewignore for the PR size gate

## v1.8.32

- chore: update github.com/bborbe/errors to v1.6.1, github.com/bborbe/service to v1.10.13, github.com/bborbe/time to v1.27.14

## v1.8.31

- chore: update Go to 1.27.1

## v1.8.30

- chore: update github.com/bborbe/run to v1.10.2, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.11, github.com/bborbe/time to v1.27.12, github.com/onsi/gomega to v1.43.0

## v1.8.29

- chore: update github.com/bborbe/errors to v1.6.0, github.com/bborbe/run to v1.10.1, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/service to v1.10.10, github.com/bborbe/time to v1.27.11

## v1.8.28

- chore: update github.com/bborbe/errors to v1.5.21, github.com/bborbe/sentry to v1.9.27

## v1.8.27

- chore: update Go to 1.27.0 and dependencies (bborbe/errors v1.5.20, bborbe/run v1.9.37, bborbe/sentry v1.9.26, bborbe/service v1.10.9, bborbe/time v1.27.10)

## v1.8.26

- chore: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0 for Go 1.27 toolchain compatibility

## v1.8.25

- chore: Update Go to 1.26.6 and update dependencies

## v1.8.24

- fix: WrapWithMetrics measures duration with the injectable libtime clock instead of time.Now
- test: add a fake-clock regression spec pinning the observed duration

## v1.8.23

- chore: Update Go to 1.26.5 and update dependencies

## v1.8.22

- fix: Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v1.8.21

- Bump go toolchain to 1.26.5
- Update bborbe/errors, sentry, service, time deps
- Update indirect bborbe deps (argument, collection, math, parse, validation)

## v1.8.20

- Bump github.com/bborbe/run to v1.9.30
- Bump github.com/bborbe/time to v1.27.4
- Bump indirect deps: bborbe/parse v1.10.15, bborbe/validation v1.4.15

## v1.8.19

- Bump bborbe/errors, run, sentry, service, time and other deps
- Update ginkgo/gomega, sentry-go, golang.org/x packages
- Make vulncheck failures surface real govulncheck errors
- Add TESTFLAGS_RACE toggle for opt-in race detection

## v1.8.18

- bump go to 1.26.4
- upgrade bborbe/* and stdlib deps
- expand golangci.yml linter config
- drop standalone errcheck/gosec from Makefile
- use stdlib errors in tests

## v1.8.17

- bump go 1.26.2 → 1.26.3
- bump bborbe/errors, run, sentry, time deps
- bump bborbe/collection, getsentry/sentry-go

## v1.8.16

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 457 to 46 lines.

## v1.8.15

- update bborbe/run to v1.9.21
- update onsi/ginkgo/v2 to v2.28.2
- update securego/gosec/v2 to v2.26.1
- update golang.org/x/vuln to v1.3.0
- update various indirect dependencies

## v1.8.14

- Update bborbe/sentry, bborbe/service, bborbe/time dependencies
- Update bborbe/argument, bborbe/collection, bborbe/math, bborbe/parse, bborbe/validation
- Update golang.org/x packages (crypto, mod, net, tools, text, term)
- Update go-git/go-git to v5.18.0 and golang.org/x/vuln to v1.2.0
- Add .dark-factory.log to .gitignore

## v1.8.13

- update Go to 1.26.2
- update bborbe/* dependencies (errors, run, sentry, service, time)
- update golang.org/x/sys, sentry-go, moby/buildkit, docker/cli
- add replace directives for anthropic-sdk-go, diskfs, ginkgolinter

## v1.8.12

- update Go dependencies
- remove golang.org/x/lint tool import
- add denis-tingaikin/go-header replace directive

## v1.8.11

- Update dependencies to fix security vulnerabilities (go-git/v5 v5.17.2, buildkit v0.29.0)

## v1.8.10

- Update go-git/go-git to v5.17.1 (fix security vulnerabilities)

## v1.8.9

- update bborbe/* dependencies
- update golangci-lint to v2.11.4
- update osv-scanner to v2.3.5
- update shoenig/go-modtool to v0.7.1

## v1.8.8

- chore: migrate from golangci-lint v1 to v2 in tools.go and Makefile
- fix: update .golangci.yml to v2 config format (version field, linters.settings, issues.exclusions)
- chore: upgrade bborbe/* dependencies to resolve golangci-lint v1/v2 module graph conflict
- fix: use go mod tidy -e to handle unresolvable ginkgolinter/types transitive dependency
- fix: correct NewWaitCron GoDoc comment format for revive exported rule
- fix: remove redundant interface compliance check in cron_metrics_test.go

## v1.8.7

- Update bborbe/* dependencies (errors, run, sentry, service, time)
- Update docker/cli to v29.3.0, securego/gosec to v2.24.7
- Remove k8s exclude blocks and replace/exclude directives cleanup
- Add anthropic-sdk-go, openai-go indirect deps; remove google generative-ai-go

## v1.8.6

- update grpc to v1.79.3 (fix GHSA-p77j-4mvh-x3m3)
- update osv-scanner to v2.3.4

## v1.8.5

- go mod update

## v1.8.4

- go mod update

## v1.8.3

- Update Go to 1.26.0

## v1.8.2

- Update Go to 1.25.7
- Update direct dependencies (errors, sentry, service, time, osv-scanner, ginkgo, gomega)
- Update indirect dependencies and tooling
- Update CI workflow to use Go 1.25.7

## v1.8.1

- Update Go to 1.25.5
- Update golang.org/x/crypto to v0.47.0
- Update dependencies

## v1.8.0

- update go and deps

## v1.7.3
- Update dependencies: bborbe/run v1.8.1 → v1.8.2
- Update dependencies: google/osv-scanner v2.2.4 → v2.3.0
- Update dependencies: incu6us/goimports-reviser v3.10.0 → v3.11.0
- Update dependencies: getsentry/sentry-go v0.36.0 → v0.36.2

## v1.7.2
- Update Go version from 1.25.2 to 1.25.4
- Update dependencies: bborbe/errors, bborbe/run, bborbe/sentry, bborbe/service, bborbe/time
- Update dependencies: google/osv-scanner, onsi/ginkgo, securego/gosec

## v1.7.1
- Improve error handling by switching from pkg/errors to bborbe/errors
- Add context parameter to error wrapping in cron expression parsing

## v1.7.0
- Add golangci-lint configuration with comprehensive linter settings
- Add security scanning tools: gosec, osv-scanner, trivy
- Update Go version from 1.24.5 to 1.25.2
- Enhance Makefile with lint, gosec, osv-scanner, and trivy targets
- Apply golines formatting for consistent line length (max 100 characters)
- Add Trivy installation step to CI workflow
- Update dependencies including bborbe/sentry, bborbe/time, and onsi/ginkgo/v2

## v1.6.1
- Update Go version from 1.24.5 to 1.25.1
- Update dependencies to latest versions including bborbe/run, bborbe/sentry, bborbe/time, prometheus/client_golang, onsi/ginkgo/v2, and others

## v1.6.0

- **BREAKING FIX**: Fix timeout context deadline issue in `NewIntervalCronWithOptions` and `NewExpressionCronWithOptions`
- **IMPORTANT**: Timeout now applies to individual action executions instead of entire cron lifecycle
- This prevents premature termination of long-running interval/expression-based crons
- Add comprehensive Go documentation for all public interfaces, structs, functions, and methods
- Add package-level documentation explaining the three execution strategies
- All existing timeout configurations will now work correctly for repeated executions

## v1.5.2

- migrate all interval functions to use libtime.Duration consistently
- fix WrapWithTimeout to accept libtime.Duration directly
- improve API consistency across all factory functions

## v1.5.2

- Important fix of ExpressionCron and IntervalCron with Options

## v1.5.1

- rename CronJobOptions -> Options 

## v1.5.0

- Add `WrapWithOptions()` function for centralized wrapper management
- Add explicit factory functions: `NewExpressionCronWithOptions()`, `NewIntervalCronWithOptions()`, `NewOneTimeCronWithOptions()`
- Add `CronJobOptions` struct with `github.com/bborbe/time.Duration` for timeout configuration

## v1.4.0

- Add Prometheus metrics integration with `WrapWithMetrics()` 
- Add timeout wrapper with `WrapWithTimeout()`
- Add parallel execution prevention support
- Add `github.com/prometheus/client_golang` dependency
- Maintain full backward compatibility

## v1.3.1

- rename NewWaitCron -> NewIntervalCron and add alias for old
- add github workflows
- add gitignores

## v1.3.0

- remove vendor
- go mod update

## v1.2.4

- go mod update

## v1.2.3

- go mod update

## v1.2.2

- go mod update

## v1.2.1

- go mod update

## v1.2.0

- add cron expression type
- add cmd for test cron expression easy
- refactor tests

## v1.1.0

- refactor
- return context cancel error
- use run.Runnable as action

## v1.0.1

- refactor
- go mod update

## v1.0.0

- Initial Version
