# x402-conformance install check

This repository exists to verify the published install line of
[oleenwang/x402-conformance](https://github.com/oleenwang/x402-conformance):

```yaml
- uses: oleenwang/x402-conformance@v1
```

It is our own smoke-test repository, not a third-party adoption. The workflow
runs the action against our own public x402 endpoint
(`https://47.85.56.25.sslip.io/v1/text/extract`) and asserts the action
resolves from the `v1` tag and reports a verdict.

Workflow runs: https://github.com/oleenwang/x402-conformance-install-check/actions
