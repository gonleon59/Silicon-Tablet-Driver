# Spec Kit pilot

This branch pilots [GitHub Spec Kit](https://github.com/github/spec-kit), pinned to
**1.4.5**, on top of public bamboo30. It is a development dependency only. The driver
code, package version, installed application and personal settings are unchanged.

## What is included

- Official `.specify/` scripts, templates and the core SDD workflow.
- Official Codex skills in `.agents/skills/`; generated commands are unmodified.
- [Project constitution](../.specify/memory/constitution.md), version 1.0.0.
- [Sleep/USB recovery pilot](../specs/001-sleep-usb-recovery/spec.md), with design,
  tasks, a manual guide and an honest pending physical verification matrix.
- A development CLI version pin in `eng/spec-kit-requirements.txt`.

Runtime event handlers are disabled (`--integration-options='--events false'`).
No optional extension, automatic commit/publish workflow or lifecycle hook is enabled.
The bundled workflow is available but is not automatically dispatched.

## Use this checkout

Install Python 3.11+ and uv, then:

```sh
uv tool install 'specify-cli==1.4.5'
specify --version
specify integration status
export SPECIFY_FEATURE_DIRECTORY=specs/001-sleep-usb-recovery
.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks
```

The `.specify/feature.json` pointer is machine-local and deliberately ignored. Select
this existing feature with the environment variable in a new checkout. Start Codex in
the repository; its generated skills use `$speckit-constitution`, `$speckit-specify`,
`$speckit-plan`, `$speckit-tasks`, `$speckit-analyze`, `$speckit-implement` and
`$speckit-converge`. This pilot already has a spec/plan/task list, so continue those
artifacts instead of creating another numbered feature.

This branch commits the Codex layout for the single-agent pilot. For a future
multi-agent team baseline, review the upstream neutral-integration guidance before
changing installed integrations. Shared specifications do not require one agent vendor.

## First pilot and next human action

[Verification](../specs/001-sleep-usb-recovery/verification.md) records 51 passing
existing software tests on macOS 27.2.1. Physical sleep, USB and dock behavior remains
pending. The previous macOS 27.2 statement still belongs to bamboo30's historical
validation; it does not certify a new sleep test.

The maintainer's next contribution is a coordinated short hardware session: save
other work, confirm tablet/dock connection, unplug/replug the tablet when requested,
then test the pen and finger. Sleep/display/gesture cases follow separately. No new
GitHub account, model API key or permission reset is needed merely for this setup.
See [the validation guide](../specs/001-sleep-usb-recovery/quickstart.md).

## По-русски

Spec Kit подключён в ветке `spec-kit-pilot`. Зафиксированы правила проекта и первый
сценарий: восстановление после отключения USB, сна дисплеев и сна Mac. Все восемь
аппаратных проверок пока ожидают выполнения; 51 успешный программный тест их не
заменяет. Для следующего шага потребуется твоё участие: переподключить планшет,
проверить перо/касания и позже выполнить согласованный сон/пробуждение.

## Provenance and updates

Generated assets come from official Spec Kit 1.4.5. Its MIT license is retained in
[licenses/SPEC_KIT_MIT.txt](licenses/SPEC_KIT_MIT.txt); original driver license and
upstream notices remain intact. Do not edit generated command/skill files by hand.
Project rules belong in the constitution and feature requirements in the specs.
Review any future CLI upgrade and regeneration diff; do not silently refresh to main.
Setup, feature artifacts and review include AI assistance.
