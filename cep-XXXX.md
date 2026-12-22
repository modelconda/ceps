# CEP XXXX - Virtual packages for GPU memory

<table>
<tr><td> Title </td><td> Virtual packages for GPU memory: <code>__cuda_mem</code>, <code>__amdgpu_mem</code>, and <code>__gpu_mem</code> </td></tr>
<tr><td> Status </td><td> Draft </td></tr>
<tr><td> Author(s) </td><td> Jannis Leidel, Ken Thompson </td></tr>
<tr><td> Created </td><td> Oct 29, 2026 </td></tr>
<tr><td> Updated </td><td> Dec 22, 2026 </td></tr>
<tr><td> Discussion </td><td> NA </td></tr>
<tr><td> Implementation </td><td> <code>__gpu_mem</code> for NVIDIA and Apple GPUs in <a href="https://github.com/modelconda/conda-model/blob/v0.2.0/src/conda_model/gpu_mem.py">conda-model 0.2.0</a> </td></tr>
<tr><td> Requires </td><td> <a href="https://github.com/conda/ceps/pull/189">The <code>__amdgpu</code> and <code>__amdgpu_arch</code> virtual packages</a>, for <code>__amdgpu_mem</code> </td></tr>
</table>

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC2119][RFC2119] when, and only when, they appear in all capitals, as shown here.

[RFC2119]: <https://datatracker.ietf.org/doc/html/rfc2119>

## Abstract

This CEP standardizes three virtual packages that report GPU memory in whole GiB. `__cuda_mem` covers
NVIDIA GPUs and `__amdgpu_mem` covers AMD GPUs, next to the existing virtual packages for each vendor.
`__gpu_mem` reports the largest GPU in the machine, including Apple GPUs, for packages that run on any
of them. A package uses these values to declare the least GPU memory it needs.

## Motivation

A model that needs 16 GiB of GPU memory installs without complaint on a machine with an 8 GiB card
and fails when it loads. The existing virtual packages can't prevent this:

| Virtual package | What it reports | With several devices | Defined in |
| --- | --- | --- | --- |
| `__cuda` | Newest CUDA version the driver supports | One value per driver | [CEP 30](https://conda.org/learn/ceps/cep-0030/) |
| `__cuda_arch` | NVIDIA compute capability | The lowest of all devices | [CEP 46](https://conda.org/learn/ceps/cep-0046/) |
| `__amdgpu` | An AMD GPU is available | Present if there is at least one | [Proposed](https://github.com/conda/ceps/pull/189) |
| `__amdgpu_arch` | AMDGPU ISA version | The device with the most compute units | [Proposed](https://github.com/conda/ceps/pull/189) |

None of them reports memory. Two cards with the same compute capability can have 8 GiB and 24 GiB.

A single value for memory would leave a gap. Some packages run only on NVIDIA GPUs, and others run on
any GPU, for example through Vulkan. On a machine with an 8 GiB NVIDIA card and a 24 GiB AMD card, the
first kind can use 8 GiB and the second kind can use 24 GiB.

## Specification

Implementing these virtual packages is RECOMMENDED. A client MAY implement some of them. A client that
implements one MUST follow this specification for it.

### Common rules

When present, the version MUST be a non-negative integer: the detected number of bytes divided by
`1024^3` and rounded down. The build string MUST be `0`. Both follow the rules for virtual packages in
[CEP 30](https://conda.org/learn/ceps/cep-0030/).

Each value is the total memory of one device. It is not the memory that is free at the moment or the
sum over several devices.

A detected amount above zero that rounds down to zero MUST be reported as version `0`. If the memory
can't be determined, the virtual package MUST be absent. A client MUST NOT report failed detection as
zero, and failed detection MUST NOT by itself make a transaction fail.

### `__cuda_mem`

`__cuda_mem` MUST be the largest total memory of any single NVIDIA device, consistent with the `total`
value from NVML's `nvmlDeviceGetMemoryInfo()`. All devices count, regardless of `CUDA_VISIBLE_DEVICES`.

It MUST be absent when `__cuda` is absent or when no NVIDIA device is found.

### `__amdgpu_mem`

`__amdgpu_mem` MUST be the total memory of the device whose architecture `__amdgpu_arch` reports, even
if another AMD device has more memory. It MUST be absent when `__amdgpu` is absent.

The total MUST be consistent with these sources:

- on Linux, the `size_in_bytes` values of the device's own memory banks in the KFD topology node that
  provides `gfx_target_version`
- on Windows, the total memory that the HIP runtime reports for the same device

### `__gpu_mem`

`__gpu_mem` MUST be the largest of these values that apply to the machine:

- `__cuda_mem`
- `__amdgpu_mem`
- on macOS arm64, `recommendedMaxWorkingSetSize` of the default Metal device. This is the operating
  system's own budget for GPU work and is lower than the installed RAM. A client MUST NOT use the
  installed RAM instead.

The first two are used after their overrides are applied.

`__gpu_mem` MUST be absent if the client detects an NVIDIA or AMD device and doesn't know its memory. A
value that leaves out a known GPU could hide a package that fits on it.

### Overrides

Each virtual package has an environment variable: `CONDA_OVERRIDE_CUDA_MEM`,
`CONDA_OVERRIDE_AMDGPU_MEM`, and `CONDA_OVERRIDE_GPU_MEM`. If it is set, a client MUST use it for that
virtual package in place of the detected value. After removing leading and trailing whitespace:

- a number that rounds down to 1 or more is reported as that integer, so `24.5` reports `24`
- the empty string, `0`, a number that rounds down to zero, a negative number, or anything that isn't
  a number makes the virtual package absent

An override doesn't make `__cuda_mem` present without `__cuda`, or `__amdgpu_mem` present without
`__amdgpu`. `CONDA_OVERRIDE_GPU_MEM` changes only `__gpu_mem`.

### Declaring a memory requirement

A package SHOULD declare the memory it needs in `constrains`, using the value for the GPUs it can run
on:

| The package runs on | Depends on | Constrains |
| --- | --- | --- |
| NVIDIA GPUs only | `__cuda` | `__cuda_mem` |
| AMD GPUs only | `__amdgpu` | `__amdgpu_mem` |
| GPUs from any vendor | neither | `__gpu_mem` |

A package that runs on one vendor's GPUs only SHOULD NOT constrain `__gpu_mem`, because the value can
come from a GPU it can't use. The dependency on `__cuda` can be direct or come from a metapackage such
as `cuda-version`.

A CUDA package that needs 16 GiB and compute capability 8.0 looks like this:

```yaml
requirements:
  run:
    - __cuda >=12
    - __cuda_arch >=8.0
  run_constraints:
    - __cuda_mem >=16
```

A package MUST NOT add these virtual packages to `depends` to request memory. A constraint on an absent
virtual package has no effect, so the package stays installable with clients that don't implement it
and on machines where memory can't be detected.

### Enforcement

A client that reports one of these virtual packages MUST NOT install a package whose constraint on it
isn't satisfied. If the client's solver doesn't apply constraints to virtual packages, the client MUST
check the packages it is about to link after the solve and stop before linking any of them.

The check MUST NOT refuse a package because a virtual package is absent. A client MAY let the user turn
the check off explicitly. A client that marks packages as unsuitable in search results SHOULD use the
same rule.

## Rationale

### Which device each value describes

A memory requirement asks whether at least one GPU can hold the model. The sum of all devices would
allow a model that fits on none of them.

For NVIDIA, the largest device is the right one. `__cuda_arch` reports the lowest compute capability
of all devices, and every device meets that, including the one with the most memory. If both
`__cuda_arch >=8.0` and `__cuda_mem >=16` hold, a single device satisfies both.

AMD needs a different rule. `__amdgpu_arch` reports the device with the most compute units, because
AMDGPU architectures have no compatibility order like CUDA's. AMD machines often have an integrated
and a discrete GPU, and an integrated GPU that shares system memory can be assigned more memory than
the card. The largest total could then belong to the integrated GPU while `__amdgpu_arch` describes
the card, and no single device would satisfy both requirements. Taking the memory from the device that
`__amdgpu_arch` describes avoids that.

### Example machines

These are the builds that conda 26.10.0 selects with conda-libmamba-solver 26.10.1 and
conda-rattler-solver 26.10.2. Each package has a 16 GiB and an 8 GiB build, and the 16 GiB build has
the higher build number. The third package has CUDA builds for 16 and 8 GiB and an AMD build for 16
GiB, preferred in the order CUDA 16, AMD 16, CUDA 8.

| Machine | Runs on any GPU (`__gpu_mem`) | CUDA only (`__cuda_mem`) | A build for each vendor |
| --- | --- | --- | --- |
| NVIDIA 8 GiB and AMD 24 GiB | 16 GiB | 8 GiB | AMD 16 GiB |
| NVIDIA 24 GiB and AMD 8 GiB | 16 GiB | 16 GiB | CUDA 16 GiB |
| NVIDIA 8 GiB | 8 GiB | 8 GiB | CUDA 8 GiB |
| AMD 24 GiB | 16 GiB | no solution | AMD 16 GiB |
| AMD 8 GiB | 8 GiB | no solution | no solution |
| NVIDIA 8 GiB and AMD of unknown size | 16 GiB, because `__gpu_mem` is absent | 8 GiB | AMD 16 GiB |

With a single shared value, the first machine has no right answer. Reporting 8 hides the 16 GiB AMD
build, and reporting 24 selects the 16 GiB CUDA build, which doesn't fit.

### Solvers that ignore the constraint

The classic solver doesn't apply `constrains` to virtual packages. On every machine above that has a
supported GPU, it selects the build with the highest build number whose dependencies are met,
regardless of memory. The check after the solve turns that into an error before anything is installed.
It can name the constraint and the override, but it can't pick the smaller build.

### Why a missing value isn't zero

Reporting zero when detection fails would block installs in containers, on build machines, and when
solving for another machine. Leaving the virtual package out keeps today's behavior there.

### Limits of a memory requirement

Each value is a total, so it doesn't account for memory that other programs use. Context length, the
KV cache, concurrent requests, and offloading to system memory also change how much a model needs.
These stay with the engine at run time.

A package that constrains `__gpu_mem` also relies on its engine to use the largest GPU. If the solver
installs an engine that supports only NVIDIA GPUs, a model can be allowed because of an AMD card that
the engine then can't use.

## Backwards Compatibility

Existing clients don't change, and a package opts in by adding a constraint.

conda-model 0.2.0 already reports `__gpu_mem`, without AMD GPUs. Packages that run only on NVIDIA GPUs
and constrain `__gpu_mem` today need to move to `__cuda_mem` before a client includes AMD GPUs in
`__gpu_mem`. Otherwise a large AMD card would allow a CUDA package that doesn't fit.

## Alternatives

- `__gpu_mem` alone was rejected because it can't be right for both CUDA packages and packages that run
  on any GPU, as the first example machine shows.
- `__cuda_mem` and `__amdgpu_mem` alone were rejected because a package that runs on any GPU would have
  to constrain both, and the smaller card would then rule it out.
- Reporting the AMD device with the most memory was rejected because it can differ from the device that
  `__amdgpu_arch` describes.
- Reporting the installed RAM on Apple silicon was rejected because the GPU can't use all of it.
- Adding up the memory of all devices was rejected because it allows a model that fits on no single
  device.
- Requiring every client to detect memory was rejected because an absent value is safe.

## Providers and detectors

Each virtual package name should have one provider. The plugins that already detect each vendor's GPUs
are the natural source, because they choose the device:

| Virtual package | Provider |
| --- | --- |
| `__cuda_mem` | [`nvidia-virtual-packages`](https://github.com/conda-incubator/nvidia-virtual-packages), which provides `__cuda` and `__cuda_arch` |
| `__amdgpu_mem` | [`amdgpu-virtual-packages`](https://github.com/traversaro/amdgpu-virtual-packages), which provides `__amdgpu` and `__amdgpu_arch` |
| `__gpu_mem` | [`conda-model`](https://github.com/modelconda/conda-model), from the two values above and Metal |

The proposed [virtual package detector protocol](https://github.com/conda/ceps/pull/191) and
[channel registration](https://github.com/conda/ceps/pull/192) let channels ship detectors that work in
every client. This CEP defines what the values mean and leaves open how a client gets them, so
detectors could report them later without changing any package.

## Open questions

1. Should the values be rounded to the nearest GiB? Cards often report slightly less than their
   nominal size. With rounding down, an RTX 4060 with 8,188 MiB reports 7, an RTX 4080 with 16,376 MiB
   reports 15, and an RTX 4090 with 24,564 MiB reports 23, so `__cuda_mem >=8` refuses an 8 GB card.
2. Which memory should `__amdgpu_mem` count on an integrated GPU: the dedicated part, or also the
   system memory it can use?
3. What should NVIDIA systems with unified memory, such as DGX Spark, report? The NVML total and the
   memory the GPU can use may differ there.
4. Should `__gpu_mem` be computed by each client from the other values, so that it needs no provider of
   its own?

## Sample Implementation

conda-model 0.2.0 implements `__gpu_mem` for NVIDIA and Apple GPUs as a conda plugin:

- [`gpu_mem.py`](https://github.com/modelconda/conda-model/blob/v0.2.0/src/conda_model/gpu_mem.py)
  detects the value and handles the override.
- [`vram_gate.py`](https://github.com/modelconda/conda-model/blob/v0.2.0/src/conda_model/vram_gate.py)
  is the check after the solve.

`__cuda_mem` and `__amdgpu_mem` have no implementation yet.

## References

- [CEP 30: Virtual packages](https://conda.org/learn/ceps/cep-0030/)
- [CEP 46: The `__cuda_arch` virtual package](https://conda.org/learn/ceps/cep-0046/)
- [Proposed CEP: The `__amdgpu` and `__amdgpu_arch` virtual packages](https://github.com/conda/ceps/pull/189)
- [Proposed CEP: Virtual Package Detector Protocol](https://github.com/conda/ceps/pull/191)
- [Proposed CEP: Channel Registration of Virtual Package Detectors](https://github.com/conda/ceps/pull/192)
- [`nvidia-virtual-packages`](https://github.com/conda-incubator/nvidia-virtual-packages)
- [`amdgpu-virtual-packages`](https://github.com/traversaro/amdgpu-virtual-packages)
- [NVIDIA Management Library documentation](https://docs.nvidia.com/deploy/nvml-api/)
- [Metal `recommendedMaxWorkingSetSize`](https://developer.apple.com/documentation/metal/mtldevice/recommendedmaxworkingsetsize)

## Copyright

All CEPs are explicitly [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
