# Archon Runner

A podtrak extension that runs Archon workflows on a Mac for the requests on a podtrak board.

This repository holds releases only. Download the `.podtrakext` file from a release and check its
SHA-256 against the one in the release notes.

## Install

Add the extension to your board:

```sh
podtrak ext add ./podtrak-archon-runner-<version>.podtrakext
```

The board shows what the extension adds, reads and does, and asks before turning it on.

## Mac Setup

The Mac program is `dist/mac.js` in the release. It needs Node 26 and Archon on the Mac.

First, make the Mac program's key once. It may only read its work and report back (permission
`archon-runner.mac`). Sign the request with your own podtrak key:

```sh
curl -X POST "https://<machine>.<tailnet>.ts.net:8443/api/v1/keys" \
  -H "Authorization: Bearer <your own podtrak key>" \
  -H "Content-Type: application/json" \
  -d '{"kind":"agent","machine":"archon-runner-mac","access":"same","permissions":["archon-runner.mac"],"expires_at":null}'
```

Give the returned key to setup when it asks. Never give your own key to the Mac program.

Then install the Mac program as a launchd service. Setup asks for the key, never takes it as an
argument, and asks before writing anything:

```sh
node dist/mac.js setup --server https://<machine>.<tailnet>.ts.net:8443
```

- `--server` must be an `https` address. Plain `http` is refused.
- `--archon <absolute path>` is the archon command. The default is `/opt/homebrew/bin/archon`.
- `--projects-folder <path>` is where project folders may be. The default is `~/dev`. Each
  `--folder-exception <absolute path>` allows one more folder.

Run setup again after each update. The Mac program and the extension must be the same version;
a Mac program of another version gets no jobs.

## Workflow Map

The `workflows` setting maps each action to an Archon workflow and its inputs. To run the `fix`
workflow for one to five issues, sometimes in another repository, set:

```text
fix=fix(issues:numbers, issue_repo:repo)
```

- `numbers` is 1 to 5 different whole numbers from 1 to 2147483647, separated by commas with no
  spaces, for example `69,70,71`.
- `repo` is a GitHub repository written as `owner/name`, for example `octo/hello-world`.

A start whose input breaks its type ends at once, naming the input. An input the start leaves out is
not passed, so the workflow's own default applies. When the run ends, the extension that started it
receives the workflow's result.

## Status

Check the service, the last contact with the board and each run:

```sh
node ~/Library/Application\ Support/podtrak-archon-runner/mac.js status
```

## Removal

Remove the Mac program first. Uninstall cancels the active runs, tells the board, stops the
service, deletes its files and prints the start of the key:

```sh
node ~/Library/Application\ Support/podtrak-archon-runner/mac.js uninstall
```

Revoke that key on the board, then remove the extension:

```sh
podtrak ext rm archon-runner
```
