<a href="https://www.playpingpong.app/"><img src="https://www.playpingpong.app/logo.png" alt="PingPong" width="96" height="96"></a>

# PingPong format

Reserved for the project format that every PingPong client shares: how requests, folders, environments and test suites are written to files, and what a client has to do with them.

**It isn't here yet.** While there is only one client, the format lives next to it in [pingpong-js/format](https://github.com/play-pingpong/pingpong-js/tree/trunk/format). It moves here when a second client starts, so that all of them can use the same version.

## How it will be used

- Each version gets a tag, such as `v1.0`.
- Each client names the version it supports, and runs that version's test cases in its own tests.
- A new feature is added here first, with a test case. The clients follow.

## All PingPong repositories

| Repository | What is in it | State |
|---|---|---|
| [pingpong-js](https://github.com/play-pingpong/pingpong-js) | Browser extension, web app, `core`, `fetch`, Node CLI, plugins and website | In use |
| **pingpong-format** | The project format: its description, schema and test cases | Reserved |
| [pingpong-rust](https://github.com/play-pingpong/pingpong-rust) | Engine, CLI and desktop app in Rust | Reserved |
| [pingpong-python](https://github.com/play-pingpong/pingpong-python) | Library and runner for Python | Reserved |
| [pingpong-go](https://github.com/play-pingpong/pingpong-go) | Library and runner for Go | Reserved |

Clients share no code. They read and write the same project files and pass the same test cases, so a collection made with one works in all of them.
