<a href="https://www.playpingpong.app/"><img src="https://www.playpingpong.app/logo.png" alt="PingPong" width="96" height="96"></a>

# PingPong project format

**Your API project as plain text: requests, environments and test suites that you can read, review and run anywhere.**

Version 1.0 · [Specification](SPECIFICATION.md) · [Test cases](cases) · [Schema for test suites](suite.schema.json)

## Why PingPong

PingPong is part of building an API, from day one. It isn't one more testing tool that comes in when the work is done.

Usually, the same knowledge about an API is written down again and again: as a request someone tries out, as a shared collection, as a test, as a script for CI and as documentation. The copies drift apart, and nobody knows which one is right. With PingPong, the first request you try while writing an endpoint **becomes** the test that protects it, the collection your team shares and the check that runs before every release. It is all kept as plain text in your project, so it grows with your API.

[Read the whole story](https://github.com/play-pingpong) and see how a project develops from the first request to CI.

## What the format adds

A project can only be used everywhere if every tool understands it in the same way. That is what this repository is for. It defines the files that all PingPong products share.

API collections usually belong to one tool. Moving them to another one loses details, and even tools that read the same file often disagree: what happens with an unknown variable? Is the number `1` equal to the text `"1"`? Does a missing value fail a check? A test suite that passes on your computer and fails in CI, because two tools read it differently, is worse than none.

The PingPong format solves this in three ways:

1. **An open base.** Requests, folders and environments are [OpenCollection](https://www.opencollection.com/) files, a standard that other tools, such as Bruno, understand too. Only test suites are an addition of our own.
2. **Precise rules.** The [specification](SPECIFICATION.md) says exactly what each check means, how variables are filled in and how a suite runs.
3. **Test cases instead of trust.** The folder [`cases`](cases) contains requests, checks and complete runs with their exact results. A tool is compatible when it passes all of them.

## An example

```
my-api/
  opencollection.yml            name of the collection, shared headers, authentication and variables
  environments/dev.yml          one file for each environment
  users/folder.yml              optional settings for a folder
  users/login.yml               one file for each request
  users/profile.yml
  suites/smoke.suite.yaml       a test suite
```

A request with two checks. It also saves a value from the response for later requests:

```yaml
# users/login.yml
info:
  name: Login
  type: http
  seq: 1
http:
  method: POST
  url: "{{baseUrl}}/login"
  body:
    type: json
    data: '{"user":"{{user}}","password":"{{password}}"}'
runtime:
  assertions:
    - expression: res.status
      operator: eq
      value: "200"
    - expression: res.body.token
      operator: isString
  actions:
    - type: set-variable
      phase: after-response
      selector:
        expression: res.body.token
        method: jsonq
      variable:
        name: token
        scope: runtime
```

An environment. The value of the secret is never written into the file:

```yaml
# environments/dev.yml
name: dev
variables:
  - name: baseUrl
    value: https://api.example.test
  - name: user
    value: ada
  - name: password
    secret: true
```

A suite that logs in and then loads the profile:

```yaml
# suites/smoke.suite.yaml
pingpong: "1.0"
info:
  name: Smoke
environment: dev
steps:
  - request: users/login.yml
  - request: users/profile.yml
```

The complete example is in [`cases/project`](cases/project).

## What you gain

- **You can read it.** A request is a short text file. You see at once what it sends and what it expects.
- **You can review it.** A changed check shows up in a pull request, like a changed line of code.
- **You can keep it.** The files work without PingPong, and with other tools that support OpenCollection.
- **You can share it safely.** Secrets appear only by name. Their values, cookies and the history never get into the files.
- **You can rely on it.** Anything that a tool doesn't understand is an error. It is never skipped quietly or counted as a pass.

## Use a project

You don't have to write these files yourself. The web app creates them when you export a collection.

| With | How |
|---|---|
| [Web app](https://www.playpingpong.app/table/) | **Export** in the menu of a collection creates the project as a zip file, and **Import** opens one |
| [Command line](https://github.com/play-pingpong/pingpong-cli) | `pingpong run my-api` runs all suites, in a terminal or in CI |
| [Core](https://www.npmjs.com/package/@pingpong-js/core) | `runSuite` runs a suite from your own JavaScript code |

## Build a tool on it

The format is open, and you can support it in any language. The [development guide](DEVELOPMENT.md) explains how to use the test cases. These clients pass all of them:

| Client | Language |
|---|---|
| [Core](https://github.com/play-pingpong/pingpong-pwa/tree/trunk/packages/core), used by the web app | TypeScript |
| [Command line](https://github.com/play-pingpong/pingpong-cli) | Rust |

## The PingPong family

Every product can be used on its own. The web app, the command line and Core all work with the same projects.

| Product | Use it to | Status |
|---|---|---|
| [**Web app**](https://www.playpingpong.app/table/) | Build requests, collections and test suites, run them, and see why something failed | Available |
| [**Browser extension**](https://github.com/play-pingpong/pingpong-extension) | Let the web app reach servers that don't allow requests from web pages | Available for [Chrome](https://chromewebstore.google.com/detail/pingpong-api-testing-tool/gbabdmkdmcdoiniobiijnlkamaplleaa) and [Firefox](https://addons.mozilla.org/firefox/addon/pingpong-api-testing-tool/), in review for Safari |
| [**Command line**](https://github.com/play-pingpong/pingpong-cli) | Run projects in a terminal and in CI/CD | Available |
| [**Core**](https://www.npmjs.com/package/@pingpong-js/core) | Run projects from your own JavaScript code | Available |
| [**Fetch**](https://www.npmjs.com/package/@pingpong-js/fetch) | Call APIs from your application | Available |

## Help and development

- **Questions and problems:** the [support page](https://www.playpingpong.app/support) helps with common ones and says how to reach us.
- **Bugs and ideas:** open an [issue](https://github.com/play-pingpong/pingpong-format/issues).
- **Working on the code:** [DEVELOPMENT.md](DEVELOPMENT.md) explains the setup, the structure and the tests. The [contributing guide](https://github.com/play-pingpong/.github/blob/trunk/CONTRIBUTING.md) applies to all PingPong projects.
- **Security problems:** please report them [privately](https://github.com/play-pingpong/.github/blob/trunk/SECURITY.md).

## License

[MIT](LICENSE). PingPong is a product of [0xlabs.space](https://www.0xlabs.space), developed by [0xdps](https://www.dps.codes/).
