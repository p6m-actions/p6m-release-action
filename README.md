# P6m Release Action

![Latest Release](https://img.shields.io/github/v/release/p6m-actions/p6m-release-action?style=flat-square&label=Latest%20Release&color=blue)

## Description

## Usage

## Customer setup

This action creates its commit and tags as the **P6M Ybor GitHub App** (`p6m-ybor[bot]`).
If the repository uses GitHub Rulesets that require pull requests, block direct pushes or restrict tag creation,
add the app as a bypass entity first, or the release is rejected:

- [Allow P6M Ybor Automation Through Rulesets](https://developer.p6m.dev/docs/setup/scm/github/p6m-ybor-ruleset-bypass)

The calling workflow also needs `id-token: write` so the action can exchange its OIDC token for the app credential.

## Inputs

## Outputs

## Examples