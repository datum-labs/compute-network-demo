# Publishing the images

## The container image

`.github/workflows/publish.yaml` builds and pushes to
`ghcr.io/datum-labs/compute-network-demo` using the workflow's built-in token,
on pushes to `main`, on `v*` tags, and on demand.

| Tag | When | Moves? |
| --- | --- | --- |
| `sha-<12 chars>` | every publish | no |
| `main` | pushes to the default branch | yes |
| `v1.2.3` | a `v*` tag or a published release | no |
| `latest` | a `v*` tag or a published release | yes |

The deploy manifests default to `:main` so that a fresh clone works. Pin a
`sha-` or `v*` tag for anything you intend to leave running.

Two things about this build are deliberate.

**No provenance, no SBOM, and Docker media types rather than OCI ones.**
Attestations turn the pushed artifact into an OCI image index, and the Datum
runtime that pulls this image selects a plain
`application/vnd.docker.distribution.manifest.v2+json`. That is why the
workflow does not use the shared organization publish workflow, which attaches
provenance. In `docker buildx` terms: `--provenance=false --sbom=false` plus
`--output type=image,push=true,oci-mediatypes=false`, because media types are
an exporter option rather than a build flag.

**linux/amd64 only.** A multi-platform push is a manifest list by definition,
which runs into the same thing, and there is no arm64 instance type to run it
on. The Dockerfile is architecture-neutral, so building another platform by
hand works if that changes.

### If the package ever comes out private

The package published here is public and pulls anonymously, which is why the
deploy manifests carry no image pull secret. Do not assume that of the next
one: a package created by a workflow usually inherits its visibility from the
repository, but a previous push under this organization landed as a private
package even though the repository was public, and the REST API for changing
package visibility returned 404 for it. If
`docker pull ghcr.io/datum-labs/compute-network-demo:main` ever fails
anonymously, fix it once by hand:

> GitHub → the `datum-labs` organization → **Packages** →
> `compute-network-demo` → **Package settings** → **Change visibility** →
> Public.

While you are there, "Manage Actions access" should list this repository with
Write, which the workflow needs and which is set up automatically on the first
push.

## The MicroVM image

The demo also runs unmodified on the `microvm` runtime class, which boots the
binary in its own lightweight VM with a minimal kernel. Both tiers serve the
same page, so they can be shown side by side. The `microvm` class replaced the
older `unikernel` class, which is the same runtime under its old name.

The microvm class does not boot ordinary container images. It needs a Compute
image: an OCI index whose platform is `datum/x86_64` and whose layer carries an
EROFS root filesystem. `.github/workflows/publish-microvm.yaml` builds one with
`datumctl compute build` and pushes it to
`ghcr.io/datum-labs/compute-network-demo-microvm`, with the same triggers and
tags as the container image above. Pull requests build it without pushing.

The workflow runs a pinned `datumctl-compute` release and checks its archive
against the release's SHA-256 before running it. To upgrade, change
`DATUMCTL_COMPUTE_VERSION` and `DATUMCTL_COMPUTE_SHA256` together; the hash is
the `datumctl-compute_Linux_x86_64.tar.gz` line of that release's
`checksums.txt`. The build needs nothing beyond the workflow's built-in token:
it runs on the Docker Engine's own BuildKit, and it pushes with the Docker
login the workflow already does.

### Pin it by digest

Every tag of one build points at the same index, and the workflow fails if
one does not. The publish job writes the reference to pin, in
`ghcr.io/datum-labs/compute-network-demo-microvm@sha256:...` form, to the
run's summary and to the job's `ref` output (with `image` and `digest`
alongside). Anything that must not change under it, such as the portal's
"Try the Demo!" workload, should use that form rather than a tag. To read the
digest a tag points at today:

```sh
docker buildx imagetools inspect ghcr.io/datum-labs/compute-network-demo-microvm:main \
  --format '{{.Manifest.Digest}}'
```

### Make the package public, once

The first push creates the package, and it may come out private, as the
container package's note above describes. The workflow's token cannot change
package visibility, so an organization admin has to do it by hand, once:

> GitHub → the `datum-labs` organization → **Packages** →
> `compute-network-demo-microvm` → **Package settings** → **Change visibility**
> → Public.

Check it from a machine that is not logged in to `ghcr.io`:

```sh
docker buildx imagetools inspect ghcr.io/datum-labs/compute-network-demo-microvm:main
```

Until that works, a workload on the microvm class cannot pull the image without
an image pull secret.

### Why Dockerfile.datum

`datumctl compute build` uses `Dockerfile.datum` when it is present, and the
workflow also names it with `-f`. That file differs from the general-purpose
`Dockerfile` in two ways the packager cares about. It ends at `scratch`,
because the root filesystem is held in guest RAM and every unused file costs
memory at boot. And it leaves `WORKDIR` at `/`, because the packager emulates a
non-root `WORKDIR` by wrapping the entrypoint in a shell, and a scratch image
has no shell to wrap it with. The distroless `:nonroot` bases set
`WORKDIR /home/nonroot`, which is why they cannot be packaged as they are.

The binary itself needs no special linking: it is the same `CGO_ENABLED=0`
static build the container image uses, and `--analyze` checks the entrypoint
before packaging.

### Building it by hand

With Docker running and the compute plugin installed, the same build works
locally:

```sh
SOURCE_DATE_EPOCH=$(git log -1 --format=%ct) \
  datumctl compute build --analyze -f Dockerfile.datum \
  --push --output <REGISTRY>/<NAMESPACE>/compute-network-demo-microvm:<TAG> .
```

Setting `SOURCE_DATE_EPOCH` makes a rebuild of the same commit produce the same
digest. `deploy/microvm/10-workload.yaml` points at the published image; change
it if you deploy your own build.
