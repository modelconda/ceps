# CEP XXXX - Model pointer files

<table>
<tr><td> Title </td><td> Model pointer files </td></tr>
<tr><td> Status </td><td> Draft </td></tr>
<tr><td> Author(s) </td><td> Jannis Leidel, Ken Thompson </td></tr>
<tr><td> Created </td><td> Oct 29, 2026 </td></tr>
<tr><td> Updated </td><td> Dec 22, 2026 </td></tr>
<tr><td> Discussion </td><td> NA </td></tr>
<tr><td> Implementation </td><td> <a href="https://github.com/modelconda/conda-model-core/tree/v0.2.2">conda-model-core 0.2.2</a> </td></tr>
</table>

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC2119][RFC2119] when, and only when, they appear in all capitals, as shown here.

[RFC2119]: <https://datatracker.ietf.org/doc/html/rfc2119>

## Abstract

This CEP standardizes schema version 2 of `conda-model.json`, a small JSON file in a model package. The
file names the model, its engine and task, and the exact weight files to download when they are needed.
It contains no weights, and installing it requires no network access.

## Motivation

A conda package can pin a model's engine and dependencies, but weights often take up several
gigabytes. A pointer pins the exact weight files and leaves them out of the package. Because the format
is public, conda, pixi, serving tools, and applications can all read the same model metadata without
importing a particular Python implementation.

## Specification

### Location and ownership

A model package MUST install exactly one UTF-8 JSON pointer at:

```text
<prefix>/share/conda-model/<model_id>/conda-model.json
```

The directory name and the pointer's `model_id` MUST be equal. The pointer MUST be a regular file, not a
symlink, and MUST be directly in that directory, with no symlinks in its path. It belongs to the package
like any other file and MUST be listed in the package's `info/paths.json`, as
[CEP 34](https://conda.org/learn/ceps/cep-0034/) requires. Downloading the weights MUST NOT change it.

The `model_id` `engines` is reserved, because that directory holds engine descriptors. A pointer MUST NOT
use it in any combination of upper and lower case, compared with Unicode case folding, since some
filesystems ignore case. Clients that look for pointers or clean up leftover files MUST skip every such
variant.

### Path components

`model_id`, every `files[].filename`, and every component of a `layout` value MUST be one safe
relative path component. As in [CEP 17](https://conda.org/learn/ceps/cep-0017/), the paths have to stay
inside their directory. A component:

- MUST be non-empty valid UTF-8 and MUST NOT be `.` or `..`
- MUST NOT contain `/`, `\\`, any of `<>:"|?*`, or a control character U+0000 through U+001F
- MUST NOT end in a space or period
- MUST NOT be a reserved Windows device name (`CON`, `PRN`, `AUX`, `NUL`, `COM1` through `COM9`, or
  `LPT1` through `LPT9`). To check this, take the part before the first period, remove trailing spaces,
  and ignore case.

Paths built from these values MUST remain inside the pointer directory. Absolute paths and path
traversal are invalid.

### Required top-level fields

| Field | Rule |
| --- | --- |
| `schema_version` | Integer, exactly `2`. |
| `model_id` | One safe path component that equals the name of the installed directory. It can't be `engines` in any case variant. |
| `format` | Non-empty string with the weight format. |
| `quant` | Non-empty string with the quantization or precision. |
| `engine` | Non-empty string with the name of the engine package. |
| `task` | Non-empty string with the model's task. |
| `license` | Non-empty string with the license of the weights. |
| `source_revision` | Non-empty upstream revision that can't change. If `files` is non-empty, exactly 40 lowercase hexadecimal characters of a commit. |
| `files` | Array of file entries. It is empty for a package that only takes part in the solve or in hardware checks. |
| `weights_subpath` | String. With one declared file, exactly its `filename`. Otherwise the empty string. |

The weights path of a model with one file is that file. With several files it is the pointer directory.
A model with an empty `files` array has no weights path.

### File entries

Each `files` entry MUST contain:

| Field | Rule |
| --- | --- |
| `filename` | One safe path component. The file is placed next to the pointer under this name. |
| `source_url` | A non-empty valid HTTPS URL with a hostname and no character U+0000 through U+0020. |
| `source_sha256` | Exactly 64 lowercase hexadecimal characters: the SHA-256 of the complete file. |
| `size_bytes` | A positive integer: the exact size of the complete file in bytes. |

Every URL MUST point to the file at `source_revision`. The revision, the size, and the SHA-256 together
pin the content, so a branch or a tag that can move is not a valid revision for remote files. HTTP is
not permitted.

Filenames MUST be unique after Unicode NFC normalization and case folding. A filename MUST NOT be
`conda-model.json`, MUST NOT start with `.conda-model-owned-`, and MUST NOT start with `.airllm-ref-`. All
three checks ignore case. Clients use the two prefixes to record which files they created and which
files they derived from the weights.

For the formats `safetensors` and `diffusers`, which are loaded by Python, a filename MUST NOT end in `.py`
in any case variant. Otherwise a pointer could bring in Python code from a model repository, and an
engine could run it through a mechanism such as `trust_remote_code`. Helper code that a model needs
belongs in the engine's adapter, where it is reviewed.

### Optional top-level fields

#### `layout`

Some engines expect the weights in subdirectories. The OPTIONAL `layout` field is an object that maps
declared filenames to relative POSIX paths for an engine adapter. Each value MUST contain one or two
safe components separated by `/`. It MUST NOT be absolute. Every key MUST name a declared file. A file
that isn't in the map keeps its own filename.

After applying the map, no two files may have the same path once it is NFC-normalized and case-folded,
and no file's path may also be used as a directory. `layout` doesn't change where files are stored. They
stay flat in the cache and in the environment, and the adapter arranges its own view of them.

#### `interface`

When present, `interface` MUST be a string with at least one character that isn't whitespace. It names
an interface specific to the task and has no effect on finding the pointer or downloading the weights.

#### `engine_args`

When present, `engine_args` MUST be an array of literal argument strings. Each item MUST be non-empty
valid UTF-8 and MUST NOT contain NUL. Clients MUST NOT replace placeholders, environment variables, or
shell expressions in these strings and MUST pass each one as a separate argv entry, never as a shell
command.

A model's arguments MUST NOT select network binding, authentication, TLS, or a different model, because
the engine descriptor sets those. The following arguments are forbidden, including their `--flag=value`
or `-m=value` forms:

```text
--host  --port  --api-key  --api-key-file  --ssl-key-file  --ssl-cert-file  -m  --model
```

This covers the exact flag and the exact flag followed by `=`. A longer option that starts with the same
characters is allowed.

When a client launches a server from an engine descriptor, the order of arguments MUST be: the
descriptor's arguments, authentication arguments if there are any, the pointer's `engine_args`, and
then extra arguments from the user. The user's arguments come last so that they can override the
model's.

#### `source_purl`

When present, `source_purl` MUST be a string beginning with `pkg:`. It is OPTIONAL and records where the
model came from. It MUST NOT replace the pointer's URLs, revision, sizes, or hashes when a client
downloads or verifies files.

For a Hugging Face PURL of the form `pkg:huggingface/...@<rev>`, `<rev>` MUST equal `source_revision`.
Clients check this when they read the pointer, because the JSON Schema can only check the `pkg:` prefix.

### Unknown keys and versioning

Unknown top-level keys and unknown keys inside a file entry MUST NOT by themselves make a schema version
2 pointer invalid. Readers SHOULD preserve them when they write the file back and MUST NOT assign
standardized meaning to a key they don't recognize. Every rule above still applies to the known fields.

New OPTIONAL fields that are backwards compatible may be added within schema version 2. A breaking
change to required fields or their meaning requires a new schema version. Version identifiers follow
[CEP 25](https://conda.org/learn/ceps/cep-0025/): a numeric major version and at most a numeric minor
version, compared using conda version ordering.

The canonical schema is [`conda-model.v2.schema.json`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/schemas/conda-model.v2.schema.json).
Its `additionalProperties` settings allow unknown keys in the same places. Its `$id` is a placeholder until
the schema has a published URL.

### Validation beyond JSON Schema

JSON Schema 2020-12 can't compare some of these values, so conforming implementations MUST also check
that:

- the installed directory name equals `model_id`
- `weights_subpath` equals the filename when there is one file
- filenames are unique after normalization
- every key in `layout` names a declared file, and no two paths collide
- the revision in a Hugging Face PURL equals `source_revision`

The conda-model-core tests run the same valid and invalid pointers through the schema and through its
own validator. They test the checks above against the validator alone.

## Proposed CEP 34 amendment

CEP 34 should add `./share/conda-model/` to the installed content it recognizes. This CEP and the ones
that build on it define the model directories and the reserved `engines` directory there. Pointers and
descriptors are still ordinary package files listed in `info/paths.json`, so no new way of linking files
is needed. Downloaded weights are not package metadata.

## Rationale

The package contains metadata that is small enough to review, and the client manages the large weight
files. HTTPS, a fixed revision, exact sizes, and SHA-256 make the remote files reproducible without
putting them in the package. Keeping the files flat makes it easy to share them through hardlinks and
to clean them up. `layout` serves engines that need directories without moving anything in the cache.

Allowing unknown keys means that a new optional field doesn't need a new schema version. Clients still
check the known fields and the forbidden `engine_args`, so an unknown key can't be used to get around the
rules for launching servers or for paths.

## Backwards Compatibility

Pointers with schema version 2 already allow additional fields. Existing readers can ignore
`engine_args` and `source_purl`. Readers that launch servers need the new rules to pass the arguments a
model depends on. No existing pointer has to add `source_purl`. Reserving `engines` keeps a model from
using the directory that holds engine descriptors.

## Security

A package already contains engine code that runs on the user's machine. A pointer must not add ways to
write outside its directory, follow symlinks, or run downloaded Python. Clients MUST validate paths
before writing, MUST refuse symlinks as pointers and as destinations, and MUST verify the exact size and
SHA-256 before putting weights in place. A model's arguments can't set network binding or credentials.

## Alternatives

- Putting all weights in conda packages was rejected because of their size, the duplication, and the
  cost to channels.
- A central model index that changes over time was rejected in favor of one pointer in each model
  package.
- Shell command strings in pointers were rejected in favor of literal argv entries and a separate
  engine descriptor.
- Rejecting every unknown key was rejected because schema version 2 could then never gain a field.

## Sample Implementation

In conda-model-core 0.2.2, [`ensure.py`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/src/conda_model_core/ensure.py)
validates pointers and layouts and finds the weights path.
[`conda-model.v2.schema.json`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/schemas/conda-model.v2.schema.json)
is the machine-readable schema.

## References

- [CEP 17: Optional Python site-packages path in repodata](https://conda.org/learn/ceps/cep-0017/)
- [CEP 25: Versioning of existing conda standards](https://conda.org/learn/ceps/cep-0025/)
- [CEP 34: Contents of conda packages](https://conda.org/learn/ceps/cep-0034/)
- [Package URL specification](https://github.com/package-url/purl-spec)
- [JSON Schema 2020-12](https://json-schema.org/specification-links#2020-12)

## Copyright

All CEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
