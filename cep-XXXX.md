# CEP XXXX - Model engine descriptors

<table>
<tr><td> Title </td><td> Model engine descriptors </td></tr>
<tr><td> Status </td><td> Draft </td></tr>
<tr><td> Author(s) </td><td> Jannis Leidel, Ken Thompson </td></tr>
<tr><td> Created </td><td> Oct 29, 2026 </td></tr>
<tr><td> Updated </td><td> Dec 22, 2026 </td></tr>
<tr><td> Discussion </td><td> NA </td></tr>
<tr><td> Implementation </td><td> <a href="https://github.com/modelconda/conda-model-core/tree/v0.2.2">conda-model-core 0.2.2</a> </td></tr>
<tr><td> Requires </td><td> <a href="https://github.com/modelconda/ceps/blob/model-pointer/cep-XXXX.md">CEP XXXX: Model pointer files</a> </td></tr>
</table>

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC2119][RFC2119] when, and only when, they appear in all capitals, as shown here.

[RFC2119]: <https://datatracker.ietf.org/doc/html/rfc2119>

## Abstract

This CEP standardizes schema version 1 of `conda-model-engine.json`, a JSON file in an engine package that
says how the engine serves each task. A client combines it with the model pointer's `engine_args` and the
user's own arguments to start a server, so it doesn't need a built-in list of commands for every engine.
The CEP covers `serve` only.

## Motivation

A pointer names a model and its weights. It doesn't say which program serves them, which protocol that
program speaks, or at which endpoint. If every client keeps its own copy of that information, the copies
stop matching the engine that is installed. A descriptor in the engine package is pinned together with the
program it describes, and clients in any language can read it.

## Specification

### Location and ownership

Every conforming engine package MUST install one UTF-8 JSON descriptor at:

```text
<prefix>/share/conda-model/engines/<engine>/conda-model-engine.json
```

`<engine>` and the descriptor's `engine` field MUST be the same safe path component and MUST equal the
`engine` in the pointer of the model that uses it. The descriptor MUST be a regular file, not a symlink, and
a client MUST refuse a path that contains symlinks. The file belongs to the package and is listed in
`info/paths.json`. There is no index shared between engines.

A descriptor with `"serve": {}` describes an engine that can't serve models. That is different from a missing
descriptor. A client that follows this CEP MUST treat a missing descriptor as a broken engine installation
and SHOULD advise reinstalling the engine. It MUST NOT silently fall back to a built-in command. If a
descriptor has no entry for the pointer's task, the engine can't serve that model.

### Top-level fields

| Field | Rule |
| --- | --- |
| `schema_version` | Required integer, exactly `1`. |
| `engine` | Required safe path component. Equals the directory name and the pointer's `engine`. |
| `runtime` | Required non-empty string with the name of the wrapped runtime, for diagnostics and identification. |
| `serve` | Required object with one key per task. It MAY be empty. |

A descriptor can have additional top-level fields. Clients MUST NOT reject it solely because they don't know
one of them. conda-model adds `module`, `run`, and `chat` for its own use, and this CEP doesn't define them.
Version identifiers follow [CEP 25](https://conda.org/learn/ceps/cep-0025/). Fields that are backwards
compatible may be added within version 1. A breaking change to the fields or to how servers are launched
requires a new schema version.

### Serve entries

Each `serve` key is a non-empty task name and MUST be matched exactly against the pointer's `task`. Each value
MUST contain the following fields, except those marked OPTIONAL:

| Field | Rule |
| --- | --- |
| `binary` | Non-empty command name that is one safe path component without placeholders, or exactly `${PYTHON}`. |
| `args` | Array of strings with the arguments. Only the placeholders below are valid. |
| `protocol` | Non-empty name of the protocol, such as `openai` or `systemone/v1`. |
| `endpoint` | Absolute path of the endpoint beginning with `/`, not a URL with a host. |
| `auth` | OPTIONAL object containing exactly one of `flag` or `env`, each a non-empty string. |
| `extra_args` | OPTIONAL boolean. Defaults to `true`. |
| `request_model` | OPTIONAL model name to use in requests to the server: `${WEIGHTS}`, `${MODEL_ID}`, or a non-empty literal without `${`. |

Unknown keys in a serve entry or its `auth` object MUST NOT by themselves make a version 1 descriptor invalid.
Known fields MUST be validated strictly. NUL is invalid in command, protocol, endpoint, authentication, and
task strings. Apart from the entries in `args`, a string that has to be non-empty MUST contain at least one
character that isn't whitespace. An `auth.env` value MUST also match `[A-Za-z_][A-Za-z0-9_]*`.

`protocol` and `endpoint` describe the API that the engine offers, for routing and diagnostics. Clients MUST
NOT infer a decision endpoint from a text-generation protocol or the other way around. The two values don't
describe the format of requests.

### Placeholders

Only these placeholders are valid in `args`:

| Placeholder | Value at launch |
| --- | --- |
| `${PYTHON}` | Absolute path of the Python interpreter in the target environment. |
| `${PREFIX}` | Absolute prefix of the target environment. |
| `${WEIGHTS}` | Verified weights file or directory from the model pointer. |
| `${HOST}` | Host the server should bind to. |
| `${PORT}` | Port of the server, in decimal. |

A `binary` that is a command name MUST NOT contain a placeholder. `${PYTHON}` as the `binary` is the same
interpreter as in `args`. On Windows the client looks for `<prefix>/python.exe` first and then uses the normal
lookup.

A placeholder is replaced directly within its argv entry. Clients MUST NOT invoke a shell, expand the result
again, expand other environment variables, or accept any other `${...}` name. A `$` that doesn't begin `${` stays
as it is. Empty argument strings are allowed. Each array entry becomes exactly one argv entry.

### Model name in requests

A client that routes requests to several servers has to know which model name each server expects. It MUST
validate `request_model` before using it:

- `${WEIGHTS}` is the same verified path that was passed to the server.
- `${MODEL_ID}` is the ID of the installed model. It is valid only in this field, not in `args`.
- A literal is passed on unchanged.

Other placeholders, empty values, and NUL are invalid. If the field is absent, the name isn't known, and the
client MUST NOT guess it. Clients that don't route requests MAY ignore the field.

A pointer's `engine_args` MUST NOT change the name that the engine declares. A user's arguments can change how
the server behaves, and the declared name may then be wrong. Servers may include the name in their responses,
even when it is a local path.

### Finding the binary

A command name is looked up inside the target prefix, never through the `PATH` of the calling process.
conda-model-core looks in this order:

- On platforms other than Windows: `bin/`, `Library/bin/`, then `Scripts/`. It tries the name as written and
  then with `.exe`.
- On Windows: `Library/bin/`, `Scripts/`, then `bin/`. It tries the name with `.exe` and then as written.
  Clients MUST NOT launch a `.bat` or `.cmd` file in any case variant, even if the descriptor names it, because
  Windows may run batch files through a command shell even when they are launched directly.

The first regular file that qualifies is used. If there is only a batch file, the client MUST refuse to launch
it and SHOULD advise installing a native executable. If the binary is missing, the engine installation is
broken, and the error names the binary, prefix, engine, and runtime. Descriptors contain no paths, so the same
JSON works on every platform.

### Authentication and launch order

With `auth: {"flag": "--api-key"}`, a requested API key is added to the arguments as that flag followed by the
key. With `auth: {"env": "ENGINE_API_KEY"}`, the key is set in the server's environment under that name and MUST
NOT also be added to argv. Descriptor files MUST NOT contain credentials.

If `auth` is absent and the caller requests an API key, the client MUST refuse, because the server would start
without authentication. If no key is requested, a missing `auth` doesn't prevent serving.

The argv of the server MUST be built in this order:

1. the binary
2. the descriptor's `args` with placeholders replaced
3. the authentication flag and key, when `auth.flag` applies
4. the pointer's literal `engine_args`
5. the user's extra arguments, when `extra_args` is true

With `auth.env`, step 3 changes the server's environment and leaves argv alone. If `extra_args` is false, the
user's extra arguments MUST NOT be added. conda-model-core prints a warning and ignores them. An engine that
needs other environment variables has to set them in its own code, because descriptors can't declare them.

The client executes this argv directly. Supervising the process, routing requests, health checks, and keeping
several models loaded are outside this CEP.

### Example

```json
{
  "schema_version": 1,
  "engine": "llamacpp-engine",
  "runtime": "llama.cpp",
  "serve": {
    "text-generation": {
      "binary": "llama-server",
      "args": ["-m", "${WEIGHTS}", "--host", "${HOST}", "--port", "${PORT}"],
      "protocol": "openai",
      "endpoint": "/v1",
      "auth": {"flag": "--api-key"},
      "request_model": "${MODEL_ID}"
    },
    "decision": {
      "binary": "llama-server",
      "args": ["-m", "${WEIGHTS}", "--host", "${HOST}", "--port", "${PORT}"],
      "protocol": "systemone/v1",
      "endpoint": "/v1/systemone",
      "auth": {"flag": "--api-key"}
    }
  }
}
```

A pointer may add arguments that its model needs, such as `["--ctx-size", "8192"]`. It may not replace `-m` or
the host, port, authentication, or TLS settings. The user's arguments come last so that they can override the
others.

### Portability and validation

For a given engine build, the descriptor MUST be byte-identical across target subdirs. It MUST NOT contain a
build host, an absolute prefix, a path for one platform, or a command for one channel. Builds that pin
different versions of a runtime MAY support different tasks, but entries for a task they share MUST use the
same command. The binary lookup and the placeholders take care of platform differences.

JSON Schema can check the shape of a descriptor. It can't compare `engine` with the directory or the pointer,
pick the entry for the pointer's task, or check for symlinks and paths that leave their directory. Conforming
clients MUST perform those checks themselves.

The schema in conda-model-core,
[`conda-model-engine.v1.schema.json`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/schemas/conda-model-engine.v1.schema.json),
also validates conda-model's own `module`, `run`, and `chat` fields. This CEP doesn't require the rules for those
fields or conda-model's checks for serving decisions. The schema's `$id` is a placeholder until it is published.
The conda-model-core tests run descriptors through both the schema and its own validator, and test the
comparisons and filesystem checks separately.

## Rationale

Only the engine package can keep the launch command in step with its own program. With one fixed path per
engine, packages never write to the same file. Entries are keyed by task because an engine can use the same
program and arguments for two tasks and still speak a different protocol for each. Literal argv arrays and a
few placeholders work on every platform without a shell.

An empty `serve` object says explicitly that an engine can't serve. Requiring a descriptor keeps an old
built-in command from being used with a newer engine. Package pins keep conda-model-core and the descriptors
in step, but they don't show that every other client version is compatible.

## Backwards Compatibility

Older clients can ignore the new file. Existing pointers don't change, apart from the OPTIONAL `engine_args`
that the pointer CEP specifies. Clients that use descriptors need engines that contain one. With an older
engine they report an incomplete installation and don't guess. This CEP doesn't standardize how `run`, `chat`,
or `decide` start an engine.

conda-model's `module`, `run`, and `chat` fields are allowed because version 1 accepts unknown fields. To serve
decisions safely, conda-model also requires `run.decision`, and it refuses an older descriptor that has only
`serve`, with a message to upgrade the engine. When a decision command uses Python, conda-model checks that it
matches the declared adapter before it offers to serve or downloads weights. These restrictions apply to
conda-model only. A client that implements just this CEP may ignore the extra fields, but it doesn't get
conda-model's safety checks. Combinations of different clients and engines need testing before anyone claims
that they are broadly compatible.

Staying on version 1 is a provisional choice for the portable fields. Serving decisions with conda-model is
not backwards compatible. If other clients need to serve decisions from older descriptors, we should
reconsider a versioned capability or another compatibility path. A breaking change to how servers are launched
would require a new version.

## Security

Descriptors and pointers come from packages the user already trusts. Validation still prevents ambiguous
paths, unknown placeholders, and leaked credentials. No shell is involved. API keys are supplied at launch and
never stored in JSON, and with `auth.env` they stay out of the process's argv. A client must refuse a request
for authentication that it can't fulfill.

## Alternatives

- A general language for commands or plugins was rejected. This proposal covers only `serve`.
- A table of engines in each client was rejected because it stops matching the installed engine.
- Absolute paths to binaries were rejected because they break when a prefix is relocated or the platform
  changes.
- One descriptor per model was rejected because the launch command belongs to the engine. The pointer holds
  only the arguments that a model needs to work correctly.
- A shared index of engines was rejected because packages that are installed independently would all write to
  one file.

## Sample Implementation

conda-model-core loads descriptors in
[`engine_descriptor.py`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/src/conda_model_core/engine_descriptor.py)
and uses them in [`dispatch.py`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/src/conda_model_core/dispatch.py).
The llama.cpp, MLX, and vLLM descriptors contain the serve commands for those engines. Engines that can't serve
have an empty `serve` object.

conda-model-core also validates `module`, `run`, and `chat`, which it uses itself. For supported tasks, it runs
the declared module with the target environment's Python in isolated mode. The native run and chat modes are
built in and can't be extended through descriptors.

For decisions, `run.decision` selects one of two modes:

- `systemone-server` is built in. It requires a `llama-server -m ${WEIGHTS}` command that selects no other
  model. It checks for GGUF weights and allowed pointer arguments, whatever format the pointer names.
- `python` requires a serve command that begins with `${PYTHON} -I -m`, the declared module, and
  `serve ${PREFIX} ${WEIGHTS}`.

Both commands must pass the requested host and port through `--host ${HOST}` and `--port ${PORT}`. The check for
`llama-server` also covers its short flags and flags written with underscores, and it allows only a known set of
arguments in descriptors and pointers. If the native decision server uses authentication, the flag is
`--api-key`. Arguments that the user adds after `--` can still override these. If the decision metadata is missing,
the error says to upgrade the engine, and conda-model-core never guesses from the engine's name. None of this
is part of the CEP.

The schema describes the portable fields and conda-model's own. The
[`model-swap`](https://github.com/modelconda/examples/tree/main/apps/model-swap) example validates and uses
`request_model`. conda-model-core doesn't route requests and ignores the field.

## Open questions

`model-swap` reads descriptors as an independent client. `request_model` answers its question about which name
to use in requests. These questions remain, and none of them is a requirement for version 1:

- Should a serve entry declare an endpoint for health or readiness? `model-swap` uses `<endpoint>/models` for
  OpenAI entries, and nobody has verified that this works for every engine.
- Should a machine-readable list of installed models include the descriptor path or the final argv? Otherwise
  each client keeps finding and validating the descriptor and building its own argv.
- How should clients find and route protocols other than OpenAI's, including `systemone/v1`, without treating
  them as OpenAI? llama-swap 262 routes `/v1/systemone` but rejects `capabilities.out: [decisions]`, so
  `model-swap` skips decision entries.

## References

- [CEP XXXX: Model pointer files](https://github.com/modelconda/ceps/blob/model-pointer/cep-XXXX.md)
- [CEP 25: Versioning of existing conda standards](https://conda.org/learn/ceps/cep-0025/)
- [CEP 34: Contents of conda packages](https://conda.org/learn/ceps/cep-0034/)
- [JSON Schema 2020-12](https://json-schema.org/specification-links#2020-12)

## Copyright

All CEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
