<p><a href="https://usemont.com"><img src="https://raw.githubusercontent.com/usemont/.github/main/assets/logo.svg" alt="Mont" width="150" height="40"></a></p>

# Mont CLI

Create editable native video projects and render MP4s from reusable workflows with Mont's command-line video editor.

<table>
  <tr>
    <td width="33%" align="center"><a href="https://github.com/usemont/workflows/tree/main/templates/kinetic/stretch-row-repeater"><img src="https://raw.githubusercontent.com/usemont/workflows/main/assets/previews/stretch-row-repeater-square.gif" alt="Stretch Row Repeater native Mont render" width="260"></a><br><a href="https://github.com/usemont/workflows/tree/main/templates/kinetic/stretch-row-repeater">Stretch Row Repeater</a></td>
    <td width="33%" align="center"><a href="https://github.com/usemont/workflows/tree/main/templates/kinetic/letter-inflate-swell"><img src="https://raw.githubusercontent.com/usemont/workflows/main/assets/previews/letter-inflate-swell-square.gif" alt="Letter Inflate Swell native Mont render" width="260"></a><br><a href="https://github.com/usemont/workflows/tree/main/templates/kinetic/letter-inflate-swell">Letter Inflate Swell</a></td>
    <td width="33%" align="center"><a href="https://github.com/usemont/workflows/tree/main/templates/kinetic/spiral-type"><img src="https://raw.githubusercontent.com/usemont/workflows/main/assets/previews/spiral-type-square.gif" alt="Spiral Type native Mont render" width="260"></a><br><a href="https://github.com/usemont/workflows/tree/main/templates/kinetic/spiral-type">Spiral Type</a></td>
  </tr>
</table>

Native Mont renders · editable projects + MP4 output · landscape, portrait, and square templates.

## Use Mont with an agent

Install the native CLI for your platform. From your project root, copy [Mont's seven skills](https://github.com/usemont/skills) for Codex without prompts:

```sh
npx --yes skills add usemont/skills --agent codex --skill '*' --copy --yes
```

Or install the Codex plugin:

```sh
codex plugin marketplace add usemont/skills
codex plugin add mont@mont
```

The plugin uses `mont` on your PATH. Check `mont --version` and `mont --help` in the same shell as the agent.

## Linux: render a local project

Install the [signed Debian 12 preview](docs/install.md#linux) on amd64 or arm64. From a writable directory:

```sh
out=$(mktemp -d "$PWD/mont-demo.XXXXXX")
mont --json -C "$out" workflows run /usr/share/mont/example/video-workflow.mont.json
mont --json -C "$out/source-project" validate
```

Open `source.mp4` under `$out`. Expect a six-second animation and keep `source-project/` for edits. Use this native result: preview.8 can reorder B-frames on video import, including in the example's reimported variants. See [import guidance](https://github.com/usemont/skills/blob/main/skills/mont/SKILL.md#check-compressed-inputs-before-import) and the [Linux motion example](https://github.com/usemont/skills/blob/main/skills/mont-motion-design/SKILL.md#linux-preview8-direct-native-tsx-without-the-live-catalog).

## macOS: try a template

**macOS 14+ · Apple Silicon · Node.js 22+**

```sh
npx --yes usemont@0.1.0-preview.18 templates preview morph-text
```

Media import and H.264/AAC MP4 rendering use macOS media frameworks.
Keep npm optional dependencies enabled.

`npx usemont@preview` selects preview.18. Pin an exact version for reproducible CI.
The default npm channel still selects the older `0.1.0-preview.17` preview.

Alternatively, `brew install usemont/tap/usemont` installs the native `mont`
executable. npm and Homebrew update independently. Existing `@usemont/cli`
installs require explicit package-name migration; project lockfiles stay pinned.

[More templates](https://github.com/usemont/workflows#readme) · [Installation and updates](https://github.com/usemont/mont-cli/blob/main/docs/install.md).
Windows is not available.

## Edit locally on macOS

```sh
mont templates create stretch-row-repeater ./my-video
mont edit ./my-video
# Export from the browser, or:
mont -C ./my-video render --output ./my-video.mp4
```

The bundled web editor saves scene inputs back to TSX and project edits to the
local workspace. Keep the command running while editing.

## Optional account on macOS

```sh
mont auth login
mont auth status
mont auth logout
```

The account icon in `mont edit` shares the CLI session. Local editing and export
need no account; credentials stay in the operating system's credential store.

Output is readable by default. Add `--json` for agents, scripts, or `jq`.

## Published workflows and local runs

Named catalog commands below require a current macOS CLI. On Linux preview.8, run a local workflow file instead; local history commands still work.

```sh
mont workflows list
mont workflows show explainer
mont workflows run explainer --inputs inputs.json --config providers.json --run-id demo
mont workflows runs
mont workflows status demo
mont workflows resume demo
mont workflows cancel demo
```

`list` discovers the published catalog; `runs` reads local persisted history.
`run` also accepts an existing local file or explicit path such as `./recipe.mont`.
A missing local path fails without falling back to the network. See the
[explainer workflow](https://github.com/usemont/workflows/tree/main/workflows/explainer)
for required inputs and provider endpoint/model/environment-key configuration;
never place raw API keys in config files.

Catalog discovery and published execution fetch the official repository freshly,
pin assets to one commit, and fail explicitly when offline. New catalog entries
require no binary rebuild. Downloaded workflow sources are retained under
`out/<name>-sources/`; persisted local runs can be inspected/resumed offline.

[Releases](https://github.com/usemont/mont-cli/releases) · [Report a bug](https://github.com/usemont/mont-cli/issues) · [Security](https://github.com/usemont/mont-cli/security/advisories/new) · [Agent skills](https://github.com/usemont/skills)

Mont CLI is proprietary software by **Nauchu AB**; release `TERMS.txt` applies. [Workflows](https://github.com/usemont/workflows) and [skill source](https://github.com/usemont/skills) are Apache-2.0.
