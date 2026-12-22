# CEP XXXX - Model weights client behavior

<table>
<tr><td> Title </td><td> Model weights client behavior </td></tr>
<tr><td> Status </td><td> Draft </td></tr>
<tr><td> Author(s) </td><td> Jannis Leidel, Ken Thompson </td></tr>
<tr><td> Created </td><td> Oct 29, 2026 </td></tr>
<tr><td> Updated </td><td> Dec 22, 2026 </td></tr>
<tr><td> Discussion </td><td> NA </td></tr>
<tr><td> Implementation </td><td> <a href="https://github.com/modelconda/conda-model-core/tree/v0.2.2">conda-model-core 0.2.2</a>, <a href="https://github.com/modelconda/conda-model/tree/v0.2.0">conda-model 0.2.0</a> </td></tr>
<tr><td> Requires </td><td> <a href="https://github.com/modelconda/ceps/blob/model-pointer/cep-XXXX.md">CEP XXXX: Model pointer files</a> </td></tr>
</table>

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC2119][RFC2119] when, and only when, they appear in all capitals, as shown here.

[RFC2119]: <https://datatracker.ietf.org/doc/html/rfc2119>

## Abstract

This CEP defines how clients download, verify, share, and remove the weight files that a model pointer
names. Installing a pointer never downloads weights. A client downloads them on first use or when the
user asks, stores them in a shared cache under their SHA-256, and moves them next to the pointer only
after verifying them. It removes them only when it can show that it created them and nothing uses them.

## Motivation

Model packages should stay small and installable offline and still lead to the exact weights. Downloads
during installation make a local transaction slow and dependent on the network. If files aren't
verified and moved into place in one step, an interrupted download or two clients working at once can
leave a broken file behind. When all clients follow the same rules, they can share a cache and still get
the exact files.

## Specification

### Installation and optional prefetch

A client MUST be able to install a model pointer while offline and without fetching any file in its
`files` array. By default, a transaction installs only what is in the package.

Clients MUST NOT download weights during installation (prefetch) unless the user explicitly opts in. Even
then, a client MUST skip the prefetch when offline and MUST NOT let a failed prefetch fail, roll back, or
block the transaction. A prefetch fills the cache and doesn't have to put files into the environment.

The conda-model plugin prefetches only when `CONDA_MODEL_PREFETCH` is exactly `"1"`. Any other value means
off. Other clients can use a different setting.

A client MAY print a notice that weights will download on first use and how to fetch them earlier. Printing
it MUST NOT require hashing cached files. Checking the size and file type is enough for the notice, but the
client MUST NOT present that check as verification. Quiet and offline modes MAY leave the notice out.

### When weights are downloaded

A client MUST download and place the weights on the first `run`, `chat`, `serve`, or `decide` that needs
them, or when the user explicitly requests `fetch`. Before writing anything, the client MUST load and
validate the pointer, check its location and `model_id`, and reject the pointer if it or any directory in
its path is a symlink.

Each declared file goes next to `conda-model.json` under its `filename`, whatever `layout` says. If something
is already there and it is a symlink or not a regular file, the client MUST refuse to continue. A pointer
without files needs no download and has no weights path.

A client MUST NOT accept a file just because it exists. A file is complete only if its size and full SHA-256
match the pointer, or if a valid verification stamp shows that it hasn't changed (see
[Verification stamps](#verification-stamps)). An explicit `fetch` MUST verify the full file even when there is
a stamp.

### Cache location and ownership

Unless overridden, the shared cache is:

```text
<root>/conda-model-cache
```

`root` is the install prefix up to its first `envs` segment, or the whole prefix if it has no such segment.
Segments are separated by the platform's native path separator, and a client MUST convert the prefix to
that form first. A base environment therefore uses its own prefix, and a named conda environment uses its
conda root. Pixi environments under `<project>/.pixi/envs/` share `<project>/.pixi/conda-model-cache`.

A non-empty `CONDA_MODEL_CACHE` replaces the whole cache path. It names the cache directory itself, not its
parent. An empty value has no effect.

A writable cache MUST be a regular directory, not a symlink, and contain a regular file named
`.conda-model-cache-v1` that marks it as owned. The exact UTF-8 content of that file, including the trailing
newline, is:

```text
owned by conda-model-core
```

Before relying on the marker, a client MUST confirm that the file it opened is the file it inspected. A
client MAY create the default cache, or adopt an empty cache without a marker, by creating the marker
atomically. It MUST NOT automatically adopt a directory from `CONDA_MODEL_CACHE` that already contains files.
Automatic deletion in the cache MUST require a valid marker.

### Downloading into the cache

Each complete file is stored under its lowercase SHA-256. conda-model-core names it
`<cache>/<sha256><suffix>`. The optional suffix is the last extension of the source filename and isn't part
of the file's identity.

A client MUST download into a temporary file with a unique name on the same filesystem as the cache, so
that downloads running at the same time never share a partial file. It MUST write the data to that file as
it arrives, fail if there is more than `size_bytes`, and at the end require both the exact size and the exact
SHA-256. It MUST then atomically rename the verified file to its final cache path. A failed or interrupted
download MUST remove its temporary file. If another download has already put a matching file there, a client
MAY use that file and doesn't have to report an error.

Clients choose how they handle redirects and other network details, but they MUST NOT weaken the pointer's
HTTPS, size, or digest requirements.

### Placing files in the environment

To place a cached file next to the pointer, a client MUST:

1. Create a staging directory with a unique name in the pointer directory.
2. Hardlink the cached file into it if possible. If that fails, for example because the cache is on another
   filesystem, copy the cached regular file without following a symlink.
3. Verify the full size and SHA-256 of the staged file, in case the cached file changed in the meantime.
4. Record that the client created the file, as described below.
5. Atomically rename the staged file to its final path and remove the staging directory.

The final rename MUST occur only after verification. Existing regular files are never modified in place. If
several clients place the same file at once, each of them moves a complete, verified file. A temporary name is
never used as a model's path.

For each file it places, conda-model-core writes a receipt named
`.conda-model-owned-<sha256-of-UTF8-filename>.json` in the pointer directory. It is a small JSON object with
the integer `schema_version: 1`, the exact `filename`, the `sha256`, and a positive `size_bytes`, and it is
written atomically before the file is moved into place. When a file was copied, the receipt is what later
shows that the client created it. A receipt doesn't replace verifying the content.

### Verification stamps

Once a file has been verified, hashing it again on every use is unnecessary if the client can tell that it
hasn't changed. On POSIX, a client SHOULD record a stamp for the file's inode after a full verification:

```text
<cache>/verified/<sha256>-<st_dev>-<st_ino>.json
```

The stamp records `size`, `mtime_ns`, and `ctime_ns` as integers. A later check MAY skip hashing only for a
regular file of the declared size whose device, inode, size, mtime, and ctime match the stamp. If the stamp is
missing, unreadable, malformed, or doesn't match, the client MUST verify the full file. A stamp only saves
time. Anyone who can write to the cache can also write a stamp.

Moving a file into place can change its ctime. Right after the rename, a client MAY record a stamp with the
new ctime if the device, inode, size, and mtime still match the verified staged file. Later checks MUST match
both timestamps in that stamp.

On Windows, clients MUST hash the complete file on every verification, because the creation time and
timestamps that users can set don't guarantee what ctime does on POSIX. An explicit full verification hashes
the file on every platform.

### Garbage collection

When a model is unlinked, clients SHOULD remove the files they created for it in the environment. They SHOULD
also offer a way to do this for clients that have no uninstall hooks. Cleanup, if implemented, MUST keep files
that belong to packages and files it doesn't recognize. It MUST remove a leftover weight file only if a valid
receipt and a full content match show that the client created it, or if its inode matches a file in the owned
cache. Pointer scans and cleanup MUST skip the reserved `share/conda-model/engines` directory.

After cleaning up environments, a client MAY remove derived files that nothing references and then cached
files with a hardlink count of at most one. It keeps every file named by a pointer that is still installed
under the same cache root. Derived files MUST be considered first, because they can hold hardlinks to cached
files. A derived directory that is marked to be kept, or locked by a process that is writing to it, MUST NOT
be collected. A stamp MAY be removed once its cached file is gone.

Automatic cleanup of the shared cache MUST be limited to an owned cache. conda-model-core doesn't
automatically clean a cache set through `CONDA_MODEL_CACHE`, so users who choose that location stay in control
of it.

## Rationale

Keeping downloads out of the transaction makes offline installation reliable. Prefetch is still useful for
filling a cache, and because it can't fail a transaction, it adds no new way for an install to break. The
notice tells users about the coming download without hashing several gigabytes on every install.

Storing files under their hash means identical weights are stored once. With hardlinks, the link count shows
whether an environment still uses a cached file. Copies and receipts cover the case where the cache is on
another filesystem. Unique temporary names and atomic renames keep partial files out of sight when a download
is interrupted or runs next to another one. Stamps on POSIX avoid repeated hashing and can be deleted at any
time, and Windows keeps the simpler rule of always hashing.

## Backwards Compatibility

Existing pointers already work this way. Clients that used to prefetch by default can keep doing so only if
the user opts in. Existing caches stay valid if they have the marker and matching content. Older tools can
still read installed pointers without taking part in cleanup.

## Security and failure behavior

Every file is checked against its declared digest before use, whether it was just downloaded or already
there. Refusing symlinks, keeping paths inside their directory, and moving only verified files into place
prevent a file from being swapped or written to the wrong location. The cache marker keeps a client from
deleting files in a directory it doesn't own.

A failed prefetch is not an error. If an explicit fetch or a download on first use fails, the client MUST
report it and MUST NOT return a weights path as if it had succeeded.

## Alternatives

- Downloading weights on every install was rejected because it breaks offline installation and ties large
  downloads to package transactions.
- Downloading separately for each environment without a shared cache was rejected because it stores the same
  files several times.
- Accepting a file because it exists or has the right size was rejected, except for the notice.
- Stamps that rely on timestamps were rejected on Windows, because its timestamps don't behave like ctime on
  POSIX.

## Sample Implementation

In conda-model-core 0.2.2:

- [`ensure.py`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/src/conda_model_core/ensure.py) places files and writes receipts.
- [`fetch.py`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/src/conda_model_core/fetch.py) downloads files and keeps the stamps.
- [`paths.py`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/src/conda_model_core/paths.py) finds the cache and checks its marker.
- [`gc.py`](https://github.com/modelconda/conda-model-core/blob/v0.2.2/src/conda_model_core/gc.py) cleans up.

In conda-model 0.2.0, [`prefetch.py`](https://github.com/modelconda/conda-model/blob/v0.2.0/src/conda_model/prefetch.py)
handles prefetching and the notice. The plugin's link and unlink hooks run the matching steps.

## References

- [CEP XXXX: Model pointer files](https://github.com/modelconda/ceps/blob/model-pointer/cep-XXXX.md)
- [CEP 34: Contents of conda packages](https://conda.org/learn/ceps/cep-0034/)
- [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119)

## Copyright

All CEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
