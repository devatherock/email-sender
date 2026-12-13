# Changelog

## [Unreleased]
### Changed
- chore(deps): update cimg/openjdk docker tag to v21.0.12
- chore(deps): update plugin org.springframework.boot to v3.5.16
- fix(deps): update dependency dnsjava:dnsjava to v3.6.5
- fix(deps): update dependency org.apache.groovy:groovy-json to v4.0.33
- chore(deps): update alpine docker tag to v3.24.2
- fix(deps): update dependency org.projectlombok:lombok to v1.18.48
- chore(deps): update alpine docker tag to v3.24.4
- chore(deps): update cimg/openjdk docker tag to v21.0.13
- chore(deps): update gradle to v9.9.1
- chore(deps): update gradle to v9.9.2
- chore(deps): update plugin com.diffplug.spotless to v8.12.0
- chore(deps): update gradle to v9.9.3
- fix(deps): update dependency dnsjava:dnsjava to v3.7.1
- fix(deps): update dependency org.springdoc:springdoc-openapi-starter-webmvc-ui to v2.10.1
- chore(deps): update alpine docker tag to v3.25.0
- fix(deps): update dependency org.xerial:sqlite-jdbc to v3.54.1.0
- fix(deps): update dependency org.yaml:snakeyaml to v2.7
- chore(deps): update cimg/openjdk docker tag to v25
- chore(deps): update gradle to v9.9.4
- fix(deps): update dependency org.xerial:sqlite-jdbc to v3.55.0.0
- chore(deps): update devatherock/email-sender docker tag to v2
- fix(deps): update dependency org.springdoc:springdoc-openapi-starter-webmvc-ui to v3

## [2.0.0] - 2026-09-06
### Added
- Used cache for integration tests
- Integration tested the arm image
- Persisted build reports
- Tests for YAML input
- [#25](https://github.com/devatherock/email-sender/issues/25): Custom error response for validation errors
- [#14](https://github.com/devatherock/email-sender/issues/14): Tests for sends to bcc addresses
- Unit and integration tests for sends using embedded SMTP server
- [#3](https://github.com/devatherock/email-sender/issues/3): Built a native image using graalvm

### Changed
- chore: Configure Renovate
- Configure Mend Bolt for GitHub
- fix(deps): update dependency org.simplejavamail:simple-java-mail to `6.7.6`
- chore(deps): update templates orb to v0.7.0
- chore(deps): update devatherock/graalvm docker tag to v21
- chore(deps): update plugin io.spring.dependency-management to v1.1.7
- fix(deps): update dependency dnsjava:dnsjava to v3.6.3
- fix(deps): update dependency jakarta.validation:jakarta.validation-api to v3.1.1
- fix(deps): update dependency org.yaml:snakeyaml to v2.5
- fix(deps): update dependency org.projectlombok:lombok to v1.18.42
- chore(deps): update plugin org.graalvm.buildtools.native to v0.11.3
- chore(deps): update gradle to v9.2.1
- chore(deps): update plugin com.diffplug.spotless to v8.1.0
- fix(deps): update dependency org.apache.groovy:groovy-json to v4.0.29
- fix(deps): update dependency org.xerial:sqlite-jdbc to v3.51.1.0
- fix(deps): update spock monorepo to v2.4-groovy-4.0
- chore(deps): update plugin org.springframework.boot to v3.5.9
- chore(deps): update alpine docker tag to v3.24.1
- chore(deps): update cimg/openjdk docker tag to v21.0.11
- Upgraded `springdoc-openapi-starter-webmvc-ui` to `2.9.0`
- chore(deps): update plugin org.graalvm.buildtools.native to v0.11.5

### Removed
- Dependency check plugin

## [1.0.0] - 2023-05-31
### Added
- [#6](https://github.com/devatherock/email-sender/issues/6): Unit tests
- Dependency check plugin
- Used [Wiser](https://github.com/voodoodyne/subethasmtp/blob/master/Wiser.md) for integration tests
- [#8](https://github.com/devatherock/email-sender/issues/8): Integration tests

### Changed
- Upgraded gradle to `7.6.1` and java to `17`
- Upgraded spring boot to `3.0.6`
- Upgraded snakeyaml to `2.0`
- Upgraded groovy to `4.0.11`
- Updated dockerhub readme in CI pipeline
- Built a multi-arch docker image

## [0.2.0] - 2022-11-04
### Added
- Config required to deploy to `render.com`

### Removed
- Deployment to heroku

## [0.1.2] - 2020-06-14
### Changed
- Enabled `/metrics` endpoint to monitor memory utilization

## [0.1.1] - 2020-06-14
### Changed
- Let emails be sent with from address in request, when using the embedded SMTP server

## [0.1.0] - 2020-06-14
### Added
- Initial version
- Configuration to be able to send email using a non-embedded SMTP server