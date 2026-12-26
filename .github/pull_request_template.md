# Description

<!-- Please provide a brief description of the changes in this pull request. -->

## Category (Required)

_Please select one or more categories that apply to this change._

- [ ] **Core Protocol**: Changes to the base communication layer, global context, or breaking refactors. (Requires Technical Council approval)
- [ ] **Governance/Contributing**: Updates to GOVERNANCE.md or CONTRIBUTING.md. (Requires Governance Council approval)
- [ ] **Capability**: New schemas (Discovery, Cart, etc.) or extensions. (Requires Maintainer approval)
- [ ] **Documentation**: Updates to README, or documentations regarding schema or capabilities. (Requires Maintainer approval)
- [ ] **Infrastructure**: CI/CD, Linters, or build scripts. (Requires DevOps Maintainer approval)
- [ ] **Maintenance**: Version bumps, lockfile updates, or minor bug fixes. (Requires DevOps Maintainer approval)
- [ ] **SDK**: Language-specific SDK updates and releases. (Requires DevOps Maintainer approval)
- [ ] **Samples / Conformance**: Maintaining samples and the conformance suite. (Requires Maintainer approval)
- [ ] **UCP Schema**: Changes to the `ucp-schema` tool (resolver, linter, validator). (Requires Maintainer approval)
- [ ] **Community Health (.github)**: Updates to templates, workflows, or org-level configs. (Requires DevOps Maintainer approval)

## Related Issues

<!-- Link to any related issues here. e.g., "Fixes #123" -->

## Checklist

- [ ] I have followed the [Contributing Guide](https://github.com/Universal-Commerce-Protocol/.github/blob/main/CONTRIBUTING.md) (including Conventional Commits title requirements and `!` for breaking changes).
- [ ] I have updated the documentation (if applicable).
- [ ] My changes pass all local linting and formatting checks.
- [ ] I have added tests that prove my fix is effective or that my feature works.
- [ ] New and existing unit tests pass locally with my changes.
- [ ] (For Core/Capability) I have included/updated the relevant JSON schemas.
- [ ] (For Core/Capability) Any new capability, extension, or payment handler is vendor-neutral (`dev.ucp.*`) rather than organization-specific (which should be [self-hosted](https://ucp.dev/latest/specification/overview/#namespace-governance) under the organization's reverse-domain namespace).
- [ ] (For Breaking Schema Changes / Deprecations) I have used the [`transition` annotation](https://github.com/Universal-Commerce-Protocol/ucp-schema#schema-transitions) rather than changing field visibility or removing a field directly.
- [ ] (For SDK repos) I have regenerated models by running `generate_models.sh` at the repository root. Schema changes merged into `ucp` need no action here: they are dispatched to [`python-sdk`](https://github.com/Universal-Commerce-Protocol/python-sdk) and [`js-sdk`](https://github.com/Universal-Commerce-Protocol/js-sdk) automatically by [`dispatch-sdk-sync.yml`](https://github.com/Universal-Commerce-Protocol/ucp/blob/main/.github/workflows/dispatch-sdk-sync.yml).

## Screenshots / Logs (if applicable)

<!-- If applicable, add screenshots or log output to help explain your changes. For any edits to the rendering of UCP.dev content, a screenshot is appreciated; for fixes, a before/after comparison is especially helpful for reviewers. -->
