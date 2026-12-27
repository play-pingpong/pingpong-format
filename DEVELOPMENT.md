# Developing with the project format

This guide is for two groups of people: those who build a tool that reads PingPong projects, and those who want to change the format itself. For an introduction, see the [readme](README.md). The rules are in the [specification](SPECIFICATION.md).

## What is in this repository

```
pingpong-format/
├── SPECIFICATION.md      The rules
├── suite.schema.json     JSON schema for test suites
└── cases/                Test cases with their exact results
    ├── project/          A complete example project
    └── *.json
```

There is nothing to build or install.

## Supporting the format in your tool

Add this repository as a Git submodule and run the cases as part of your own tests. Your tool then stays on one version of the format until you update the submodule:

```bash
git submodule add https://github.com/play-pingpong/pingpong-format.git format
```

### What each file tests

| File | Tests |
|---|---|
| [`assertions.json`](cases/assertions.json) | Response, assertion, and whether it should `pass`, `fail` or be an `error` |
| [`variables.json`](cases/variables.json) | Filling in variables, and extracting values. `literal` lists extracted values. |
| [`requests.json`](cases/requests.json) | What one request sends. `request` is the request file, `collection` and `folder` are the `request` part of the files around it, `environment` and `workspace` are the environments in use, and `null` means the header must not be sent. `form` lists the parts of a form. The content of each file in it is its path. |
| [`projects.json`](cases/projects.json) | Which requests a project has, and which files are `problems`, in any order |
| [`workspaces.json`](cases/workspaces.json) | Which collections and environments a workspace has, and which paths are `problems` |
| [`runs.json`](cases/runs.json) | Whole suites: what must be sent, in order, and the exact result |

`"error": true` means the client must refuse. In `requests.json` it must also send nothing. In `runs.json`, replace the network with the listed responses, compare only the listed headers, and ignore `responseTime`, `error` text, and what an `error` step says about its response.

The [tests of Core](https://github.com/play-pingpong/pingpong-pwa/blob/trunk/packages/core/test/format.test.mjs) in JavaScript and those of the [command line](https://github.com/play-pingpong/pingpong-cli/blob/trunk/crates/pingpong-core/tests/cases.rs) in Rust show how to run them.

## Changing the format

Every client has to follow a change, so please open an [issue](https://github.com/play-pingpong/pingpong-format/issues) first. Then:

1. Change the text in the [specification](SPECIFICATION.md).
2. Add at least one test case that shows the new behavior, and that fails in a client without it.
3. Open a pull request. The clients follow after it is merged, by updating their submodule.

Changes that would give an existing project a different result need a new version of the format.

## Contributing

The [contributing guide](https://github.com/play-pingpong/.github/blob/trunk/CONTRIBUTING.md) explains how we work together: branches, pull requests and reviews. Report security problems [privately](https://github.com/play-pingpong/.github/blob/trunk/SECURITY.md).
