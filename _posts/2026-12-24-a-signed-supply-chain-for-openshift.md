---
title: "A Signed Supply Chain for OpenShift"
subtitle: "Four repositories, an air-gapped build lane and FIPS rules"
date: 2026-12-24
author: "Pattern Catalyst"
tags: [gitops, supply-chain, tekton, rhacs, air-gap, fips, openshift]
categories: [cloud-native]
canonical_project:
  name: "clavis"
  repo: "patterncatalyst/clavis"
  url: "https://patterncatalyst.github.io/clavis/"
excerpt: "A CVE in a running image is closed only when a rebuilt, scanned and signed image replaces it. clavis splits that loop across two build repositories and one delivery repository, with an air-gapped Python lane and FIPS rules in the build, and every gate is a pipeline step or an admission check."
---

A scanner reports a fixable CVE in an image that runs in production. The fix
lands in a pull request, the pull request merges, and the finding is still
open, because a merge changes source and the cluster still runs the old bytes.
The finding closes when a rebuilt image, scanned and signed, has replaced the
running one and a re-scan of that digest comes back clean.

[clavis]({{ page.canonical_project.url }}) is a reference build of that loop
for OpenShift clusters with two hard constraints: the target runs in FIPS
mode, and part of the build happens on a network with no route out. The
interesting design questions are how to split the loop across repositories,
where each gate sits, and what changes when one side of the build is
disconnected.

## Four repositories, one direction of travel

{% include excalidraw.html file="clavis-four-repos"
   alt="Two build repositories, clavis-java and clavis-python, each produce a signed image by digest with an SBOM and attestation. The digest flows into the delivery repository, clavis-gitops, which holds pinned operators, Chains settings, RHACS policies as code, admission and NetworkPolicies, and Argo CD and Rollouts delivery. An umbrella repository, clavis, holds the hands-on site, the walkthrough demo and the deck."
   caption="Build repositories produce digests; the delivery repository decides what runs" %}

Each build lane owns a repository:
[clavis-java](https://github.com/patterncatalyst/clavis-java) holds a Quarkus
service on the Red Hat build of OpenJDK 25, and
[clavis-python](https://github.com/patterncatalyst/clavis-python) holds a
FastAPI service on Python 3.14. Each carries its Containerfile, its Tekton
pipeline and its Renovate configuration. Neither knows about the cluster's
policy.

[clavis-gitops](https://github.com/patterncatalyst/clavis-gitops) is the
delivery side and the only repository that describes the cluster: pinned
operator subscriptions with manual approval, the Tekton Chains settings, RHACS
policies as code, admission policies, NetworkPolicies, and the Argo CD and
Argo Rollouts delivery being built now. The fourth repository,
[clavis](https://github.com/patterncatalyst/clavis), holds the hands-on site
and the walkthrough demo.

The split follows who changes what. A developer bumping a dependency touches a
build repository and gets a new image digest. A platform owner tightening the
admission policy touches the delivery repository and never rebuilds an image.
What crosses between them is a digest, never a tag, so the delivery side
always names exact bytes.

## The pipeline is a sequence of gates

{% include excalidraw.html file="clavis-pipeline-gates"
   alt="Six steps in order: build with a Shipwright BuildRun, SBOM with Syft (SPDX for Java, CycloneDX for Python), scan gate with roxctl image check, emit image only after the gate, sign with Tekton Chains using an x509 key, and admit with the RHACS trusted signer policy. A fixable CVE at the scan gate fails the run and nothing is signed. A wrong signer at admission blocks the workload."
   caption="Each gate can stop the image before the next step sees it" %}

Both lanes run the same Tekton shape. A Shipwright BuildRun produces the
image, Syft writes an SBOM (SPDX in the Java lane, CycloneDX in the Python lane), and then the scan gate runs `roxctl image
check` against the image by digest:

```yaml
# clavis-java/tekton/tasks/scan-gate.yaml (step script)
script: |
  set -euo pipefail
  have="$(roxctl version)"
  if [ "$have" != "$ROXCTL_EXPECTED" ]; then
    echo "roxctl is $have; this gate needs $ROXCTL_EXPECTED to match Central" >&2
    exit 1
  fi
  args=(image check --endpoint "$CENTRAL" --image "$IMAGE" --namespace "$NAMESPACE" --output table --send-notifications=false)
  roxctl "${args[@]}"
```

The version check matters on the disconnected side, where Central runs from an
offline vulnerability database and a mismatched `roxctl` reports against the
wrong data. Which policies fail the build is not in this task: a fixable-CVE
policy, stored as code in clavis-gitops, carries the "fail the build"
enforcement. The pipeline asks; the delivery repository decides.

Only a run that passes the gate reaches the `emit-image` task, and Tekton
Chains signs only what a run emits. A vulnerable image is never signed, which
makes the signature mean something at admission. Chains is configured for a
key, with the transparency log off:

```yaml
# clavis-gitops/infrastructure/tektonconfig.yaml (excerpt)
chain:
  artifacts.oci.format: simplesigning
  artifacts.oci.storage: oci
  artifacts.oci.signer: x509
  artifacts.pipelinerun.format: in-toto
  artifacts.pipelinerun.storage: oci
  artifacts.pipelinerun.signer: x509
  transparency.enabled: "false"
pipeline:
  enable-git-resolver: false
  enable-hub-resolver: false
  enable-bundles-resolver: false
  enable-cluster-resolver: true
```

Keyless signing needs a certificate authority and a transparency log the
verifier can reach, and the high side reaches neither. A key in a Secret that
the pipeline service account cannot read works offline, at the cost of key
custody and rotation. The resolver settings close a quieter hole: a pipeline
can only reference tasks that already exist on the cluster, never one fetched
from Git, a hub or an HTTP URL at run time.

## Admission is the last gate

The cluster enforces the signature when a workload is created. An RHACS policy
in clavis-gitops requires a signature from the Chains key for anything in the
delivery namespace:

```yaml
# clavis-gitops/stackrox/policies/trusted-signer.yaml.tmpl (excerpt)
spec:
  policyName: "clavis: image not signed by the Chains key"
  lifecycleStages: [DEPLOY]
  enforcementActions: [SCALE_TO_ZERO_ENFORCEMENT]
  scope:
    - namespace: "^clavis-apps$"
  policySections:
    - sectionName: chains-signature
      policyGroups:
        - fieldName: Image Signature Verified By
          values: [{value: "${SIGNATURE_INTEGRATION_ID}"}]
```

RHACS honours a break-glass annotation from anyone who can write a
Deployment, so clavis puts a Kubernetes ValidatingAdmissionPolicy in front of
it. In `clavis-apps`, only members of `clavis-release-admins` may set the
annotation, and the API server answers anyone else with `Forbidden`. An
emergency bypass stays possible and attributable to a named group.

## Crossing the air gap

{% include excalidraw.html file="clavis-airgap-lanes"
   alt="Low side, connected: the Java lane builds, scans and signs, and its signed image crosses to the high side as an image by digest. Python curation downloads exactly what uv.lock names into a bundle with SHA256SUMS and a detached signature. The bundle passes a verify step at the gate, then loads an internal PyPI mirror on the high side, where the Python build runs with --no-index --require-hashes and no egress."
   caption="The Java image crosses as an image; Python inputs cross as a verified bundle and are built on the far side" %}

The two lanes cross the gap differently. The Java lane builds, scans and signs
on the connected low side, and only the signed image crosses. The Python lane
builds on the disconnected high side, so its inputs cross instead: on the low
side, curation downloads exactly the files `uv.lock` names, bundles them with
a `SHA256SUMS` manifest and a detached signature, and the high side verifies
both before loading its mirror. The verify script is the shape of that gate;
the bundle tooling around it is still being built:

```bash
# clavis-python/transfer/verify-bundle.sh (excerpt)
openssl dgst -sha256 -verify "$PUBKEY" -signature "$BUNDLE/SHA256SUMS.sig" "$BUNDLE/SHA256SUMS"
(cd "$BUNDLE" && sha256sum --check --strict SHA256SUMS)
```

On the high side the build has no index to fall back to. Every requirement
carries a hash, and the install refuses anything that is not in the mirror
with a matching hash:

```dockerfile
# clavis-python/Containerfile (build stage, AIRGAP=1)
UVI="/opt/uv/bin/uv pip install --python $VENV_PY $FLAGS --require-hashes"; \
$UVI --no-deps --no-build-isolation --no-binary cffi -v -r cffi.txt; \
$UVI --no-build-isolation --no-binary cryptography -v -r requirements.txt; \
```

Here `$FLAGS` is `--no-index --find-links $UV_FIND_LINKS`. The namespace
enforces the same rule at the network layer: a NetworkPolicy in clavis-gitops
denies all egress from `clavis-highside` except cluster DNS, the internal
registry, RHACS Central and the API server. A build step that tries to reach
PyPI fails on the network, whatever the Containerfile says.

The scanner works the same way. The RHACS vulnerability database is
downloaded as a bundle on the connected side, checked against its checksum and
loaded into Central with `roxctl scanner upload-db`, with the `roxctl` version
matched to Central. The scan gate on the high side then runs without a network
path to the vendor feed.

## FIPS is a build rule and a runtime rule

{% include excalidraw.html file="clavis-fips-boundary"
   alt="Two columns. Proven on OpenShift Local: UBI base images pinned by digest, cryptography and cffi built from source against the system OpenSSL, usedforsecurity=False on non-security hashes, and signing, the scan gate, admission and the offline scanner database. Needs a FIPS-mode cluster: the kernel and OpenSSL in FIPS mode set at install, the Java TLS 1.3 handshake under RedHatFIPSFilter with jdk.tls.namedGroups excluding ML-KEM hybrids, and non-approved algorithms refused at runtime."
   caption="What a development cluster proves, and what only a FIPS-mode cluster can show" %}

In FIPS mode, cryptography must come from the validated module the operating
system ships. Three rules follow for the build.

- **Build from UBI.** Both images start from Red Hat Universal Base Images,
  pinned by digest, so the runtime OpenSSL and JDK are the Red Hat builds.
- **Build crypto wheels from source.** `cryptography` and `cffi` install with
  `--no-binary`, which compiles them against the system OpenSSL. A prebuilt
  wheel bundles its own OpenSSL, which is not the validated module.
- **Write FIPS-clean code.** A hash used for a cache key or a label passes
  `usedforsecurity=False`; MD5 never protects anything.

```python
# clavis-python/src/clavis_python/crypto.py (excerpt)
return hashlib.sha1(data, usedforsecurity=False).hexdigest()[:12]
```

The Java side has one runtime trap. OpenJDK 25 adds hybrid post-quantum key
exchange groups such as `X25519MLKEM768` to the default TLS 1.3 list. When the
JVM runs in Red Hat FIPS mode, the FIPS provider filter rejects ML-KEM-768, and
the JDK throws during static initialisation of its named-group table. That
breaks every TLS 1.3 handshake in the process, hybrid or classical. The
image pins an explicit list of classical, FIPS-approved groups through
`JAVA_TOOL_OPTIONS`, which the JVM reads before any class initialises:

```dockerfile
# clavis-java/Containerfile (runtime stage)
ENV JAVA_TOOL_OPTIONS="-Djdk.tls.namedGroups=secp256r1,secp384r1,secp521r1,ffdhe2048,ffdhe3072,ffdhe4096,ffdhe6144,ffdhe8192"
```

OpenShift Local proves the loop: building, scanning, signing, admitting, and
the offline install. It cannot run in FIPS mode, because FIPS is set when a
cluster is installed. The clavis walkthrough labels every step as provable on OpenShift Local
or needing a FIPS cluster, and the Java handshake fix stays in the second
column until it runs on one.

## Where the fixed version comes from

{% include excalidraw.html file="clavis-fix-source"
   alt="A finding, a CVE in a running image, leads to a question: is there a fix on a line you can take? If yes, an upstream release, which Renovate proposes as a bump. If no, a Lightwell remediated build on the same line with an .rhlw suffix. Both feed the same pipeline: SBOM, gate, sign, admit."
   caption="Renovate or Lightwell supplies the fix, and both run through the same pipeline" %}

The loop assumes someone publishes a fixed version. Renovate proposes the bump
when upstream has one on a line you can move to. Sometimes the fix exists only
on a newer major version, or a framework pins the library, and no upstream
release fixes the version you run.

[Red Hat Lightwell](https://docs.redhat.com/en/documentation/lightwell_network/current/get_started-lightwell_network_api_access)
fills that gap with security-only backports on the release line you already
run, published with an `.rhlw` version suffix, SLSA provenance and an advisory.
In clavis terms it changes one input. The pin moves to the remediated version,
and the build, the scan gate, signing and admission run unchanged. The
[Lightwell and clavis](https://patterncatalyst.github.io/clavis/docs/lightwell/)
appendix walks the integration design for both lanes, including the open
question of whether the scanner recognises the remediated build.

## What carries over

Most of this applies outside FIPS and outside an air gap.

| Choice | What it buys |
|---|---|
| Separate build and delivery repositories | Policy changes without rebuilds; image changes without policy edits |
| Digests across the boundary | The delivery side always names exact bytes |
| Scan before sign | A signature implies the image passed the gate |
| Key-based signing, log off | Verification works with no network |
| Admission on the signer, guarded break-glass | The cluster runs only pipeline output, with an attributable bypass |
| Hashed lock, no index | The build installs exactly what was reviewed |

On a connected cluster, drop the transfer gate and the offline scanner
database; the four repositories and the gates stay as they are.

## Source project

This post is drawn from [clavis]({{ page.canonical_project.url }}), a
hands-on reference for vulnerability remediation on FIPS and air-gapped
OpenShift. The modules behind each section:
[The remediation loop](https://patterncatalyst.github.io/clavis/docs/the-remediation-loop/),
[The scan gate](https://patterncatalyst.github.io/clavis/docs/scan-gate/),
[Sign with Tekton Chains](https://patterncatalyst.github.io/clavis/docs/sign-with-chains/),
[Enforce signed-only admission](https://patterncatalyst.github.io/clavis/docs/signed-only-admission/),
[Building with no network](https://patterncatalyst.github.io/clavis/docs/transfer-gate-and-offline-build/),
[FIPS: provable and deferred](https://patterncatalyst.github.io/clavis/docs/fips-provable-and-deferred/), and
[Lightwell and clavis](https://patterncatalyst.github.io/clavis/docs/lightwell/).
The code shown is pinned to these commits:
[clavis-java](https://github.com/patterncatalyst/clavis-java/tree/538e086d91d7a75665d6fd043c25d73b0f1603d6),
[clavis-python](https://github.com/patterncatalyst/clavis-python/tree/8573b9558360b03f42057b50e399d7506a0e7270), and
[clavis-gitops](https://github.com/patterncatalyst/clavis-gitops/tree/f82b5cb059e603694e8564311f5e8c6a0f5fb105).
More projects are on the [Pattern Catalyst hub]({{ site.hub_url }}).
