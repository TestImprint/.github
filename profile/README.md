# TestImprint

Plan test cases, bring in results from CI, and review failed checks before a release.

[Explore TestImprint](https://testimprint.com/features) · [Request beta access](https://testimprint.com/) · [Sign in](https://app.testimprint.com/signin)

## Try the checkout example

Is shipping still free at exactly $50? Run a small test suite and see how a one-cent boundary change appears in a JUnit report. The demo runs locally with Node.js 22+ and npm. No account or browser download is required.

```sh
git clone https://github.com/TestImprint/examples.git
cd examples
npm ci --ignore-scripts
npm test
npm run demo:failure
```

The last command reproduces an intentional failure, retries the test and verifies that the report contains just one failure.

## Developer tools

| Start here | What you can do |
| --- | --- |
| [Examples](https://github.com/TestImprint/examples) | Run the same checkout checks with Playwright, pytest or Java. |
| [GitHub Actions](https://github.com/TestImprint/actions) | Upload JUnit or JSON results from a CI job and check the verdict of a saved suite. |
| [JavaScript packages](https://github.com/TestImprint/testimprint-javascript) | Install the CLI, TypeScript SDK or Playwright reporter. |

### Install from npm

For Node.js 22 or later, choose the [CLI](https://www.npmjs.com/package/@testimprint-dev/cli), [SDK](https://www.npmjs.com/package/@testimprint-dev/sdk), or [Playwright reporter](https://www.npmjs.com/package/testimprint-playwright).

```sh
npm install --save-dev @testimprint-dev/cli
npm install @testimprint-dev/sdk
npm install --save-dev testimprint-playwright
```

## Developer previews

Try each of these MIT-licensed previews with sample data before connecting a workspace.

| Question | Start here | What to look for |
| --- | --- | --- |
| What would change if we moved our Qase cases? | [Migration preview](https://github.com/TestImprint/migrate/releases/tag/v0.1.0) | Review the local field mapping for nested suites, repeated titles and unsupported attachments. |
| Did a Python test pass on its first attempt? | [pytest reporter](https://github.com/TestImprint/testimprint-python/releases/tag/v0.1.0) | See retries, expected failures and worker assignments in a single local report. |
| Why did the release gate fail after a passing retry? | [Read-only MCP server](https://github.com/TestImprint/mcp-server/releases/tag/v0.1.0) | Run the demo without a model. Inspect the failed checks and links to the original and effective attempts. |

[Support and pilot feedback](https://github.com/TestImprint/.github/blob/main/SUPPORT.md) · [Workspace access](https://testimprint.com/)

## Inside a workspace

[![TestImprint dashboard with sample test results and release activity](https://testimprint.com/assets/tour-v1/dashboard-light-desktop.webp)](https://testimprint.com/features)

TestImprint Cloud is in private beta. The public tools and examples are MIT licensed. When opening issues, use synthetic data and remove credentials and private test logs.
