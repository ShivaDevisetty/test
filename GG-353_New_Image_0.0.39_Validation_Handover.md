# GG-353 — New `pipeline_runner:0.0.39` image validation handover

**Prepared:** 3 December 2026  
**Audience:** Bhavya / AppSec and the next ChatGPT assistant  
**Task:** Validate Rob Amos's newly published `gen-pipeline-runner-nf` Docker image for the eMudhra/emSign G3 Java trust issue. This is **GG-353**, **not** the unrelated CVE-2017-17740 OpenLDAP finding or PR #242.

## 1. Current situation and scope

Rob announced that a new `pipeline_runner:0.0.39` image has been **published to Azure Container Registry**. He says the image is scanned immediately upon publication, daily rescanning is intended, and a similar pattern is being introduced for `dev` and `main` to simplify comparison. The image is intended to undergo testing before broader deployment to Nextflow consumer repositories. **Publication ≠ deployment, and an expected daily schedule is not evidence that scheduled scans are already running.**

**New immutable image reference (copy exactly):**

```text
ourfuturehealth.azurecr.io/ourfuturehealth/gen-pipeline-runner-nf/pipeline_runner@sha256:67c713143a398b56ca2a2ba08d5bd1fb8e659fd0ef1cb2e4edaf4834d30fa106
```

**Published tag:** `ourfuturehealth.azurecr.io/ourfuturehealth/gen-pipeline-runner-nf/pipeline_runner:0.0.39`

**Previous tested development tag:** `.../pipeline_runner:0.0.39-a4`. Rob previously said this development image was not deployed when reported.

### Prior results — do not mistake them for the new image results

| Test on older `0.0.39-a4` | Observed result |
| --- | --- |
| OS | Debian 13 |
| Java | OpenJDK 21.0.13 |
| Cert packages | `ca-certificates`, `ca-certificates-java` installed |
| Java default truststore | Resolved to `/etc/ssl/certs/java/cacerts` |
| Name-based keytool search | emSign C1, C3, G1 found; no `emSign.*G3` or `AAA Certificate Services` text matches |
| Java HTTPS test | `TLS_REJECTED` / `PKIX path building failed` against Rob's test endpoint |
| Production adoption | Not verified |

The old result is useful background, **not proof** that new image `0.0.39` or deployed workloads are safe.

## 2. Rules for the next assistant

1. Proceed **one step at a time**. Ask the user for each command's actual output before interpreting it or moving on.
2. Commands are for **Windows PowerShell** with Docker Desktop in Linux-container mode; **do not paste Java code directly into PowerShell**.
3. Prefer the **digest-pinned** image above. Never replace it with a guessed tag or different image.
4. Treat every check as **read-only**. No image rebuild, deployment, registry push, deletion, certificate removal, truststore modification, or risk-exception approval.
5. Capture exact command, output, image digest/platform, and date. Redact credentials and environment secrets in shared logs.
6. Distinguish **image-level certificate validation**, **scan automation verification**, and **consumer rollout confirmation**.
7. A missing name match in `keytool` is not a definitive fingerprint match. A PKIX failure is not sufficient by itself to close GG-353.
8. If any prerequisite fails, diagnose it before continuing; report the failure as **inconclusive**, not a security pass.

## 3. Step-by-step execution — PowerShell

### Step 1 — Prerequisites, authentication, and immutable pull

Run:

```powershell
docker info
az account show --output table
az acr login --name ourfuturehealth
```

Then:

```powershell
$Image = 'ourfuturehealth.azurecr.io/ourfuturehealth/gen-pipeline-runner-nf/pipeline_runner@sha256:67c713143a398b56ca2a2ba08d5bd1fb8e659fd0ef1cb2e4edaf4834d30fa106'
docker pull $Image
docker image inspect $Image --format '{{json .RepoDigests}}'
docker image inspect $Image --format '{{.Os}}/{{.Architecture}}'
```

**Collect:** successful pull, complete `RepoDigests`, and `linux/amd64` or whatever actual platform appears. Confirm that the pulled digest matches Rob's announcement. If `docker pull` fails, stop; check ACR access/permissions and whether the digest exists. Do **not** silently substitute a different image.

**Optional:** note the source commit/CI publish job associated with this digest, if Rob provides it.

### Step 2 — Read OS, Java, and certificate packages

```powershell
docker run --rm --network none --entrypoint cat $Image /etc/os-release
docker run --rm --network none --entrypoint java $Image -version
```

If Debian-based:

```powershell
docker run --rm --network none --entrypoint dpkg-query $Image -W ca-certificates ca-certificates-java
```

**Collect:** OS ID/version, Java distribution and version, package versions. Compare with the older image but do not require identical versions. If non-Debian, find the correct distro-specific certificate package query instead.

### Step 3 — Inspect the *actual default* Java truststore

```powershell
docker run --rm --network none --entrypoint ls $Image -l /etc/ssl/certs/java/cacerts
docker run --rm --network none --entrypoint /bin/sh $Image -c 'readlink -f "$(dirname "$(readlink -f "$(command -v java)")")/../lib/security/cacerts"'
docker run --rm --network none --entrypoint keytool $Image -list -cacerts -storepass changeit
```

**Collect:** the symlink and resolved Java truststore path, whether `keytool` reads it, and number of trust entries. `changeit` is the usual default store password; if the image uses a different store configuration, investigate rather than assuming the command result applies to the running application.

### Step 4 — Search for relevant names, then verify exact affected fingerprints

```powershell
docker run --rm --network none --entrypoint /bin/sh $Image -c 'keytool -list -cacerts -storepass changeit | grep -i emsign'
docker run --rm --network none --entrypoint /bin/sh $Image -c 'keytool -list -v -cacerts -storepass changeit | grep -i -E "emSign.*G3|AAA Certificate Services"'
```

**Collect:** complete relevant matches and negative-search behavior. **No output means only that these text patterns did not match**, not that the exact affected certificate is absent. Obtain the official GG-353 advisory's **SHA-256 fingerprints** of the affected G3 certificate(s), export or list relevant truststore entries as required, and compare fingerprints exactly. Do **not** remove legitimate emSign C1/C3/G1 or unrelated G3 roots.

If the advisory's fingerprints are unavailable, record that limitation. Do not invent them.

### Step 5 — Check for Java trust overrides / custom stores

```powershell
docker image inspect $Image --format '{{range .Config.Env}}{{println .}}{{end}}' | Select-String 'JAVA|JDK|TRUST|CERT'
docker run --rm --network none --entrypoint /bin/sh $Image -c 'find /usr/lib/jvm /opt /src -type f -name "*.jks" 2>/dev/null'
docker run --rm --network none --entrypoint /bin/sh $Image -c 'find /usr/lib/jvm /opt /src -type f -name "*.p12" 2>/dev/null'
docker run --rm --network none --entrypoint /bin/sh $Image -c 'find /usr/lib/jvm /opt /src -type f -name "*.pfx" 2>/dev/null'
docker run --rm --network none --entrypoint /bin/sh $Image -c 'find /usr/lib/jvm /opt /src -name "cacerts" 2>/dev/null'
```

**Collect:** possible custom stores and relevant override flags (e.g., `-Djavax.net.ssl.trustStore`, `JAVA_TOOL_OPTIONS`, `JDK_JAVA_OPTIONS`). These file searches are **not exhaustive**; running jobs may mount a different truststore. Do not share raw environment variables if they contain secrets.

### Step 6 — Repeat Java HTTPS handshake test on the new digest

**Prerequisites:** Confirm that the test endpoint is still serving the intended affected G3 chain and that outbound access from the test container is authorized. The previous endpoint was:

```text
dv-g3b-emudhra.we-have-a-problem.com
```

Use the existing Java test only if present:

```powershell
$TestDir = Join-Path $HOME 'DockerSecurityCheck'
Test-Path (Join-Path $TestDir 'CheckTLS.java')
```

If result is `False`, use the complete self-contained Java file creation instructions in the **original attached GG-353 runbook**, or ask the next assistant to provide them. The Java test must use Java's **default trust configuration** without a trust-all manager or disabled hostname verification.

Run, **only if endpoint access is approved**:

```powershell
docker run --rm --network bridge --entrypoint java -v "${HOME}\DockerSecurityCheck:/test:ro" $Image /test/CheckTLS.java
```

Interpretation:

| Output | What it establishes |
| --- | --- |
| `TLS_REJECTED` with `PKIX path building failed` | Java rejects the presented chain at test time; supportive **only if** that chain is verified as the affected one |
| `TLS_ACCEPTED` | Investigate whether the host still serves the intended G3 chain and what trust configuration was used |
| `TEST_INCONCLUSIVE`, DNS/network failure, Java compilation issue | No security conclusion; troubleshoot |

**Collect:** exact output, time, image digest, and independent evidence of endpoint certificate chain. Do not copy the older image's TLS result forward.

### Step 7 — Verify Rob's new scanning setup

This is **separate from truststore validation**. Ask Rob or inspect authorized GitHub Actions/registry scan records:

- Identify the workflow that scans immediately after **publishing** `0.0.39`, including run ID, branch, source commit, exact pushed digest, tool and result.
- Confirm that the scheduled **daily** scan actually ran successfully; the announcement states this is intended, not yet proven.
- Check whether `dev` and `main` scans are stored separately and can be compared reliably.
- Ensure scanner findings link to the exact digest rather than a reused mutable tag.

**Do not declare daily rescanning operational until an actual scheduled execution and report are observed.**

### Step 8 — Verify consumer adoption (after image-level validation)

Rob says new `0.0.39` will be tested before wider deployment; do not assume existing jobs have updated. Nextflow consumer workflows may run as Kubernetes Jobs; finding no Azure Container App does not prove they are unused.

For **each applicable consumer**:

1. Identify current image reference in the workflow (`main`, `dev`, release branches).
2. Confirm a reviewed workflow change points to the validated image tag/digest.
3. Resolve that tag to the **same immutable digest** that passed image-level testing.
4. Check runtime JVM flags, injected env vars, mounted certificates, and custom truststores.
5. Confirm an actual execution/deployment used the new digest, not only that a PR was merged.
6. Record inactive/rare workflows requiring an update before their next execution.

Previously reported consumer references (historical only; recheck before using):

| Consumer | Previously reported `main` | Previously reported `dev` |
| --- | --- | --- |
| `gen-cohort-release-nf` | `0.0.37` | `0.0.37` |
| `gen-release-candidate-qc-nf` | `0.0.34` | `0.0.34` |
| `gen-ctre-nf` | `0.0.37` | `0.0.37` |
| `gen-eurofins-qc-nf` | `0.0.34` | `0.0.34` |
| `gen-gplc-cohort-release-nf` | `0.0.37` | `0.0.37` |
| `gen-gplc-nf` | `0.0.20` (GHCR) | `0.0.20` (GHCR) |
| `gen-simulation-nf` | Not used | Not used |
| `gen-dnax-upload` | `0.0.37` (default) | `0.0.26` (GHCR) |

The earlier `0.0.20` and `0.0.26` images were reportedly Ubuntu-based. Do not apply Debian truststore assumptions to those older consumer images.

## 4. Evidence checklist / acceptance criteria

- [ ] Exact `0.0.39` ACR digest pulled and platform recorded.
- [ ] OS, OpenJDK, `ca-certificates`, and `ca-certificates-java` versions recorded.
- [ ] Java's effective default truststore located and inspected.
- [ ] Exact affected eMudhra/emSign G3 **SHA-256 certificate fingerprint(s)** compared; any gaps documented.
- [ ] Custom truststores / overrides considered (image and consuming runtime).
- [ ] Fresh Java TLS test executed against confirmed affected endpoint chain, with full evidence.
- [ ] Publication-time vulnerability scan linked to this exact digest.
- [ ] A successful *scheduled* scan confirmed separately, when one has actually occurred.
- [ ] Applicable consumer workflow references updated and linked to validated image digest.
- [ ] Actual execution/deployment of relevant consumer jobs verified; non-running consumers tracked.
- [ ] GG-353 updated with results, evidence, unresolved questions, and InfoSec decision.

**Decision boundaries:**

- **Image-level validated:** Evidence supports that the published image's Java trust configuration does not trust the affected certificates and rejects the confirmed affected chain.
- **Scan automation validated:** Immediate and scheduled runs demonstrated against the intended digests.
- **Rollout validated:** Relevant consumer executions verified to use the approved image and intended Java trust configuration.
- **GG-353 complete:** Only after all in-scope checks and the authorized InfoSec/AppSec disposition. No status changes or approval based solely on the example command output.

## 5. Handover prompt to paste into another ChatGPT

> I am Bhavya from AppSec, continuing **GG-353 OpenJDK/eMudhra G3 certificate verification**. Rob published the new image `ourfuturehealth.azurecr.io/ourfuturehealth/gen-pipeline-runner-nf/pipeline_runner:0.0.39` with immutable digest `sha256:67c713143a398b56ca2a2ba08d5bd1fb8e659fd0ef1cb2e4edaf4834d30fa106` on/around 2 December 2026. I already tested the older nondeployed development image `0.0.39-a4` and observed Debian 13, Java 21, negative name matches for emSign G3/AAA Certificate Services, and a PKIX rejection against Rob's test endpoint. Those are historical results, not new-image evidence. Follow **the attached Markdown runbook** step by step on Windows PowerShell: authenticate to ACR, pull **the exact digest**, verify OS/Java/cert packages, inspect effective Java truststore, compare official affected fingerprints, check custom store overrides, rerun the authorized TLS test, and separately verify new publication/scheduled scans and eventual Nextflow consumer rollout. Give **one step at a time**, wait for my real output, then interpret it. Never invent results, modify truststores, push images, deploy anything, or close GG-353 just because one endpoint rejects a handshake. Begin with Step 1.

## 6. Sources supplied by user

- Rob Amos's Teams message announcing new `pipeline_runner:0.0.39`, digest, publish-time scans, planned daily rescans and rollout testing (screenshot shared 3 Dec 2026).
- Existing `GG-353 — OpenJDK / eMudhra Certificate Verification` runbook in `Pasted text(20261203-131940).txt` (user-provided, 220 lines).

**No commands were executed against the registry or image as part of preparing this handover.**
