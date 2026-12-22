---
description: Upload and submit a skill package to Prisma AIRS AI Skill Security for static analysis and receive an Allowed or Blocked verdict.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/submit-a-skill-for-scanning
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - productcategory-prisma-airs
  - informationtype-ai-supply-chain-security
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: false
  actions:
    visible: true
  anchors:
    visible: true
---

# Submit a Skill for Scanning

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License

<i class="fa-clone">:clone:</i> Organization onboarded to Strata Cloud Manager

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security Deployment Profile
{% endcolumn %}
{% endcolumns %}

Submit a skill package as a ZIP archive for AI Skill Security to statically analyze. AI Skill Security evaluates the skill against your configured security rules and produces an **Allowed** or **Blocked** verdict. Before uploading, ensure your archive meets the packaging requirements described in [Prepare a Skill Package for Upload](prepare-a-skill-package.md).

## Submitting a skill scan using Strata Cloud Manager <a href="#task-submit-skill-scm" id="task-submit-skill-scm"></a>

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Supply Chain** > **Scans**.
{% endstep %}

{% step %}
Select **New Scan**, then **Scan Skill**.

<figure><img src="../../../.gitbook/assets/new-scans.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Upload your skill codebase**.

<figure><img src="../../../.gitbook/assets/analyze-you-agent-code-bases.png" alt=""></figure>
{% endstep %}

{% step %}
For **Name your scan**, enter a descriptive name to identify this analysis (for example, `my-agent-v2.1` or `customer-support-bot`).
{% endstep %}

{% step %}
(`Optional`) For **Add a Git URL**, enter the repository URL for reference tracking.

{% hint style="info" icon="file-pen" %}
The Git URL is used for metadata tracking only.
{% endhint %}
{% endstep %}

{% step %}
Select **Start Analysis**.

The scan progresses through the following statuses:

<table>
<thead><tr><th width="176">Status</th><th width="351">Description</th><th width="176">Typical Duration</th></tr></thead>
<tbody>
<tr><td><strong>Analyzing</strong></td><td>The AI analysis engine is scanning your skill.</td><td>A few seconds; up to 5 minutes maximum.</td></tr>
<tr><td><strong>Partially Completed</strong></td><td>Some analysis results have been completed and are available, but others are still pending.</td><td>A few minutes, up to 45 minutes maximum.</td></tr>
<tr><td><strong>Completed</strong></td><td>Results are ready to view.</td><td>NA</td></tr>
<tr><td><strong>Failed</strong></td><td>Something went wrong. See <a href="ai-skill-security-troubleshooting.md">Troubleshoot AI Skill Security</a>.</td><td>NA</td></tr>
</tbody>
</table>
{% endstep %}
{% endstepper %}

## Submitting a Skill Scan Using API <a href="#task-submit-skill-api" id="task-submit-skill-api"></a>

If you'd like to submit a skill or batch of skills programmatically to AI Supply Chain Security, you can do so via our public API. See [AI Supply Chain Security API Reference](https://pan.dev/prisma-airs-model-security/api/aisecuritymodel/aisecuritymodel/) for more. We provide here an example shell script that follows the complete flow of checking and, if necessary, uploading a skill for its security analysis results. The algorithm a client should implement is summarized as follows:

1. Compute a fingerprint of the skill artifact in an uncompressed state.
2. Call `POST /v1/artifact-scans/lookup` to look up any existing scan results for the skill. If this returns a successful response, you have the scan results of your skill.
3. If that returns a 404, call `POST /v1/artifact-scans/upload-url` to get a presigned URL for uploading.
4. Upload the skill to the presigned URL.
5. Call `POST /v1/artifact-scans` to finalize the scan submission.
6. Call `GET /v1/artifact-scans/{scan_uuid}` to retrieve the scan.

To run the script and upload a skill for scanning, follow these steps:

{% stepper %}
{% step %}
[Prepare your skill(s) for upload](prepare-a-skill-package.md) on your local machine.
{% endstep %}

{% step %}
Create or select a supply chain security group with your desired skill rule configurations, and note down the supply chain security group's UUID.
{% endstep %}

{% step %}
Create a service account by following the instructions in [Configure Identity and Access Management](../get-started-with-ai-model-security/configure-identity-and-access-management-supply-chain-security.md).
{% endstep %}

{% step %}
Note the client ID and client secret of the service account.
{% endstep %}

{% step %}
Save the following script as `scan-skill.sh` to your local machine.

**scan-skill.sh**

{% code overflow="wrap" %}
```
#!/usr/bin/env bash
#
# Scan a skill zip with AI Supply Chain Security.
#
# Looks the skill up by fingerprint first and returns the existing verdict on a hit;
# on a miss, uploads the zip, creates a scan and polls it until it finishes.
#
# Usage:
#   scripts/scan-skill.sh <skill.zip> <scsg_uuid> [scan_name]
#
# Auth (one of):
#   MODEL_SECURITY_ACCESS_TOKEN      Bearer token to use as-is
#   MODEL_SECURITY_CLIENT_ID         Service account client ID (sa@<tsg_id>.iam.panserviceaccount.com)
#   MODEL_SECURITY_CLIENT_SECRET     Service account client secret
#   MODEL_SECURITY_TSG_ID            Optional; derived from the client ID when unset
#
# Optional:
#   MODEL_SECURITY_API_ENDPOINT      Data plane base URL (default: https://api.sase.paloaltonetworks.com/aims/data)
#   MODEL_SECURITY_TOKEN_ENDPOINT    OAuth token URL (default: https://auth.apps.paloaltonetworks.com/oauth2/access_token)
#   MODEL_SECURITY_SCOPE_NAME        Workspace (default: workspace_default)
#   POLL_INTERVAL_SECONDS            Seconds between polls (default: 5)
#   POLL_TIMEOUT_SECONDS             Give up polling after this long (default: 600)
#
# Requires: curl, jq, unzip, git, shasum, gcloud
#
# Output: the final scan JSON on stdout; progress on stderr.
# Exit codes: 0 ALLOWED, 2 BLOCKED, 1 error, failed scan or timeout.

set -euo pipefail

BASE_URL="${MODEL_SECURITY_API_ENDPOINT:-https://api.sase.paloaltonetworks.com/aims/data}"
BASE_URL="${BASE_URL%/}"
TOKEN_URL="${MODEL_SECURITY_TOKEN_ENDPOINT:-https://auth.apps.paloaltonetworks.com/oauth2/access_token}"
SCOPE_NAME="${MODEL_SECURITY_SCOPE_NAME:-workspace_default}"
POLL_INTERVAL_SECONDS="${POLL_INTERVAL_SECONDS:-5}"
POLL_TIMEOUT_SECONDS="${POLL_TIMEOUT_SECONDS:-600}"

log() { echo "[scan-skill] $*" >&2; }
die() { log "ERROR: $*"; exit 1; }

usage() {
  sed -n '8,9p' "$0" >&2
  exit 1
}

[[ $# -ge 2 && $# -le 3 ]] || usage
SKILL_ZIP="$1"
SCSG_UUID="$2"
[[ -f "$SKILL_ZIP" ]] || die "no such file: $SKILL_ZIP"
SCAN_NAME="${3:-$(basename "$SKILL_ZIP" .zip)}"

for cmd in curl jq unzip git shasum gcloud; do
  command -v "$cmd" >/dev/null || die "missing required command: $cmd"
done

WORK_DIR="$(mktemp -d)"
trap 'rm -rf "$WORK_DIR"' EXIT

# Calls the API. Sets HTTP_STATUS and writes the body to $WORK_DIR/response.json.
api() {
  local method="$1" path="$2" body="${3:-}"
  local args=(
    -sS -X "$method" "${BASE_URL}${path}"
    -H "Authorization: Bearer ${ACCESS_TOKEN}"
    -H "x-workspace-id: ${SCOPE_NAME}"
    -o "$WORK_DIR/response.json"
    -w '%{http_code}'
  )
  if [[ -n "$body" ]]; then
    args+=(-H "Content-Type: application/json" --data "$body")
  fi
  HTTP_STATUS="$(curl "${args[@]}")" || die "$method $path: request failed"
}

response() { cat "$WORK_DIR/response.json"; }

# Prints the scan JSON and exits with a code for its verdict.
finish() {
  local scan_json="$1"
  echo "$scan_json" | jq .
  local status outcome
  status="$(echo "$scan_json" | jq -r '.status')"
  outcome="$(echo "$scan_json" | jq -r '.eval_outcome // "none"')"
  log "status=$status eval_outcome=$outcome"
  case "$status:$outcome" in
    COMPLETED:ALLOWED) exit 0 ;;
    COMPLETED:BLOCKED) exit 2 ;;
    *) exit 1 ;;
  esac
}


# =============================================================================
# Auth: get a Bearer token
# =============================================================================
if [[ -n "${MODEL_SECURITY_ACCESS_TOKEN:-}" ]]; then
  ACCESS_TOKEN="$MODEL_SECURITY_ACCESS_TOKEN"
else
  : "${MODEL_SECURITY_CLIENT_ID:?set MODEL_SECURITY_ACCESS_TOKEN, or MODEL_SECURITY_CLIENT_ID and MODEL_SECURITY_CLIENT_SECRET}"
  : "${MODEL_SECURITY_CLIENT_SECRET:?set MODEL_SECURITY_CLIENT_SECRET}"
  TSG_ID="${MODEL_SECURITY_TSG_ID:-}"
  if [[ -z "$TSG_ID" && "$MODEL_SECURITY_CLIENT_ID" =~ ^[^@]+@([^.]+)\.iam\.panserviceaccount\.com$ ]]; then
    TSG_ID="${BASH_REMATCH[1]}"
  fi
  [[ -n "$TSG_ID" ]] || die "set MODEL_SECURITY_TSG_ID; it cannot be derived from the client ID"

  log "Requesting access token for TSG $TSG_ID"
  ACCESS_TOKEN="$(
    curl -sS --fail-with-body -X POST "$TOKEN_URL" \
      -u "${MODEL_SECURITY_CLIENT_ID}:${MODEL_SECURITY_CLIENT_SECRET}" \
      -H "Content-Type: application/x-www-form-urlencoded" \
      --data "grant_type=client_credentials&scope=tsg_id:${TSG_ID}" \
      | jq -r '.access_token // empty'
  )" || die "token request failed"
  [[ -n "$ACCESS_TOKEN" ]] || die "token response had no access_token"
fi


# =============================================================================
# Step 1: Compute the skill's fingerprint
#
# Matches ModelSec's calc_aggregate_fingerprint():
#   1. Git-style SHA1 blob ID per file: SHA1("blob <len>\0<content>")
#   2. SHA-256 over "<rel_path>:<blob_id>\n" for every file, sorted by path
# Paths are relative to the skill root. A zip holding one top-level folder (as
# zipping a folder in Finder produces) is treated as that folder, and __MACOSX/
# metadata is ignored.
# =============================================================================
log "Step 1: Computing fingerprint of $SKILL_ZIP"

EXTRACT_DIR="$WORK_DIR/skill"
mkdir -p "$EXTRACT_DIR"
unzip -q "$SKILL_ZIP" -d "$EXTRACT_DIR"
rm -rf "$EXTRACT_DIR/__MACOSX"

SKILL_ROOT="$EXTRACT_DIR"
TOP_LEVEL=()
while IFS= read -r entry; do TOP_LEVEL+=("$entry"); done < <(ls -A "$EXTRACT_DIR")
if [[ ${#TOP_LEVEL[@]} -eq 1 && -d "$EXTRACT_DIR/${TOP_LEVEL[0]}" ]]; then
  SKILL_ROOT="$EXTRACT_DIR/${TOP_LEVEL[0]}"
fi

# LC_ALL=C sorts by byte, which for UTF-8 is the same order as Python's str sort.
FINGERPRINT="$(
  cd "$SKILL_ROOT"
  find . -type f | sed 's|^\./||' | LC_ALL=C sort | while IFS= read -r rel_path; do
    printf '%s:%s\n' "$rel_path" "$(git hash-object --no-filters -- "$rel_path")"
  done | shasum -a 256 | cut -d' ' -f1
)"
[[ "$FINGERPRINT" =~ ^[a-f0-9]{64}$ ]] || die "could not compute fingerprint"
log "Fingerprint: $FINGERPRINT"


# =============================================================================
# Step 2: POST /v1/artifact-scans/lookup
#
# 201: the skill was already scanned; this records a new COMPLETED scan with its
#      verdict under the SCSG's rules. Return it.
# 404 or 5xx: a miss (or lookup unavailable); fall through to upload.
# Anything else (e.g. 400 scsg_missing_security_group) would fail the upload too.
# =============================================================================
log "Step 2: Looking up fingerprint"

api POST /v1/artifact-scans/lookup "$(
  jq -n --arg fp "$FINGERPRINT" --arg scsg "$SCSG_UUID" \
    '{fingerprint: $fp, scsg_uuid: $scsg}'
)"

case "$HTTP_STATUS" in
  201)
    log "Lookup hit; returning the existing verdict"
    finish "$(response)"
    ;;
  404 | 5??)
    log "Lookup miss (HTTP $HTTP_STATUS); uploading the skill"
    ;;
  *)
    die "lookup failed (HTTP $HTTP_STATUS): $(response)"
    ;;
esac


# =============================================================================
# Step 3: POST /v1/artifact-scans/upload-url
#
# Returns a scan_uuid and a signed URL that accepts one PUT of the zip, plus the
# headers that PUT must send exactly as given.
# =============================================================================
log "Step 3: Requesting upload URL"

api POST /v1/artifact-scans/upload-url
[[ "$HTTP_STATUS" == 200 ]] || die "upload-url failed (HTTP $HTTP_STATUS): $(response)"

SCAN_UUID="$(response | jq -r '.scan_uuid')"
UPLOAD_URL="$(response | jq -r '.upload_url')"
UPLOAD_HEADER_ARGS=()
while IFS= read -r header; do
  UPLOAD_HEADER_ARGS+=(-H "$header")
done < <(response | jq -r '.upload_headers | to_entries[] | "\(.key): \(.value)"')
log "Scan UUID: $SCAN_UUID"


# =============================================================================
# Step 4: Upload the skill to the signed URL
#
# The URL carries its own auth, so no Bearer token. GCS rejects the PUT unless it
# sends upload_headers (Content-Type and the size limit signed into the URL).
# =============================================================================
log "Step 4: Uploading $SKILL_ZIP"

UPLOAD_STATUS="$(
  curl -sS -X PUT "$UPLOAD_URL" \
    "${UPLOAD_HEADER_ARGS[@]}" \
    --data-binary "@$SKILL_ZIP" \
    -o "$WORK_DIR/upload.txt" \
    -w '%{http_code}'
)" || die "upload request failed"
[[ "$UPLOAD_STATUS" == 2?? ]] || die "upload failed (HTTP $UPLOAD_STATUS): $(cat "$WORK_DIR/upload.txt")"


# =============================================================================
# Step 5: POST /v1/artifact-scans to finalize the scan submission
#
# checksum_crc32c is the base64 CRC32C of the bytes just uploaded; the server
# compares it with what GCS stored and rejects a corrupt upload (409).
# 201 creates the scan; 200 means this scan_uuid was already submitted.
# =============================================================================
log "Step 5: Creating scan"

CHECKSUM_CRC32C="$(
  gcloud storage hash "$SKILL_ZIP" --skip-md5 --format='value(crc32c_hash)'
)" || die "could not compute CRC32C"

api POST /v1/artifact-scans "$(
  jq -n \
    --arg scsg "$SCSG_UUID" \
    --arg name "$SCAN_NAME" \
    --arg scan_uuid "$SCAN_UUID" \
    --arg crc "$CHECKSUM_CRC32C" \
    '{
      scsg_uuid: $scsg,
      artifact_type: "SKILL",
      name: $name,
      upload: {scan_uuid: $scan_uuid, checksum_crc32c: $crc}
    }'
)"
[[ "$HTTP_STATUS" == 201 || "$HTTP_STATUS" == 200 ]] \
  || die "create scan failed (HTTP $HTTP_STATUS): $(response)"


# =============================================================================
# Step 6: GET /v1/artifact-scans/{scan_uuid} until the scan finishes
#
# COMPLETED and FAILED are terminal; CLASSIFYING and ANALYZING are still running.
# =============================================================================
log "Step 6: Polling scan $SCAN_UUID"

DEADLINE=$(( $(date +%s) + POLL_TIMEOUT_SECONDS ))
while true; do
  api GET "/v1/artifact-scans/${SCAN_UUID}"
  [[ "$HTTP_STATUS" == 200 ]] || die "get scan failed (HTTP $HTTP_STATUS): $(response)"

  STATUS="$(response | jq -r '.status')"
  case "$STATUS" in
    COMPLETED | FAILED) finish "$(response)" ;;
  esac

  if (( $(date +%s) >= DEADLINE )); then
    response | jq .
    die "timed out after ${POLL_TIMEOUT_SECONDS}s; scan is still $STATUS"
  fi
  log "  status=$STATUS; checking again in ${POLL_INTERVAL_SECONDS}s"
  sleep "$POLL_INTERVAL_SECONDS"
done
```
{% endcode %}
{% endstep %}

{% step %}
Give the script permission to execute with: `chmod +x scan-skill.sh`
{% endstep %}

{% step %}
Set the `MODEL_SECURITY_CLIENT_ID` and `MODEL_SECURITY_CLIENT_SECRET` environment variables.
{% endstep %}

{% step %}
Execute the script as follows:

`./scan-skill.sh <skill.zip> <scsg_uuid> [scan_name]`
{% endstep %}

{% step %}
Use the output JSON once the polling is complete, or view the scan result in Strata Cloud Manager.
{% endstep %}
{% endstepper %}
