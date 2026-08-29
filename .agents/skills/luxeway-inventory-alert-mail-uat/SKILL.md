---
name: luxeway-inventory-alert-mail-uat
description: >-
  Inspect the production Luxeway inventory-alert mailbox UAT after the captain reports sending an email.
  Use for a read-only pass or fail decision from the deployed worker, its private receipts and quarantine metadata, and the existing stable page.
user-invocable: false
metadata:
  internal: true
---

# Luxeway inventory-alert mail UAT

Use this procedure only after the captain says a report email was sent or asks for the production mail UAT result.
This skill owns the operational procedure; the Luxeway project remains the owner of intake and release behavior.

## Safety boundary

- Use the existing `luxeway-inventory-vps` SSH alias and `/srv/luxeway-inventory-alert/compose-app` deployment.
- Use only the running Compose worker's `/etc/inventory-alert/intake.json`; do not connect to IMAP separately or copy host, account, sender allow-list, or credentials into this home.
- Keep the scheduler running and use read-only commands only.
  Never run the documented one-shot because it requires stopping the scheduler and performs intake, build, and retention mutations.
- Do not alter email flags, receipts, quarantine, accepted reports, release data, Compose configuration, Caddy configuration, containers, or volumes.
- Never print the password file, Compose environment, full intake configuration, raw EML, attachment payloads, hashes, message body, Message-ID, or private preview route.
- Treat command output as private operational evidence.
  Tell the captain only the sanitized outcome described below.

## 1. Establish the baseline

Choose `UAT_SINCE_UTC` as an ISO-8601 UTC instant immediately before the captain sent the message.
If the message has not been sent yet, record the current UTC time before asking the captain to send it.
If it was already sent, use a known pre-send time and run the pre-check immediately.
If no reliable pre-send time is available, the receipt can still be classified from a conservative earlier bound, but a new-mail release pass is inconclusive because no transition baseline can be proved.
Record the message-specific facts the captain already knows, such as the intended report date, exact decoded subject, attachment filenames, and validation-relevant report facts.
At least one recorded fact must distinguish this message from other plausible mailbox traffic; do not request a Message-ID, raw-message data, hashes, or attachment payloads.

Run this read-only pre-check.
It proves both services are running, reads the currently configured mailbox and fixed interval from the worker, and records the latest receipt and active release without exposing the account or private page path.

```bash
export UAT_SINCE_UTC='YYYY-MM-DDTHH:MM:SS+00:00'
ssh -o BatchMode=yes -o ConnectTimeout=10 luxeway-inventory-vps sh -s -- "$UAT_SINCE_UTC" <<'REMOTE'
set -eu
since=$1
cd /srv/luxeway-inventory-alert/compose-app
running=$(docker compose ps --status running --services | LC_ALL=C sort)
test "$running" = "$(printf "web\nworker")"
test "$(docker inspect --format "{{.State.Health.Status}}" "$(docker compose ps -q worker)")" = healthy
test "$(docker inspect --format "{{.State.Health.Status}}" "$(docker compose ps -q web)")" = healthy
docker compose exec -T worker python - "$since" <<'PY'
import json
import sys
from datetime import datetime
from pathlib import Path
from scripts.inventory_intake.config import load_config
from scripts.inventory_intake.storage import IntakeStorage

since = datetime.fromisoformat(sys.argv[1])
if since.tzinfo is None:
    raise SystemExit("UAT_SINCE_UTC must be timezone-aware")
config = load_config(Path("/etc/inventory-alert/intake.json"))
storage = IntakeStorage(config)

def load_active_release():
    manifest = json.loads(
        Path("/srv/releases/current/release-manifest.json").read_text(
            encoding="utf-8"
        )
    )
    return {
        key: manifest[key]
        for key in ("report_date", "revision", "built_at_utc")
    }

active_release_before = load_active_release()
receipts = []
for path in storage.receipts_root.glob("*/*.json"):
    if path.parent.name.isdigit() and path.stem.isdigit():
        receipt = storage.load_receipt(
            int(path.parent.name), int(path.stem), config.mailbox_id
        )
        if receipt is not None:
            receipts.append(receipt)
latest = max(receipts, key=lambda item: item["processed_at_utc"], default=None)
post_since_receipt_count = sum(
    datetime.fromisoformat(receipt["processed_at_utc"]) >= since
    for receipt in receipts
)
active_release = load_active_release()
print(json.dumps({
    "mailbox": config.imap["mailbox"],
    "poll_every_seconds": config.data["schedule"]["poll_every_seconds"],
    "post_since_receipt_count": post_since_receipt_count,
    "transition_baseline_ready": (
        post_since_receipt_count == 0
        and active_release_before == active_release
    ),
    "latest_receipt": None if latest is None else {
        key: latest.get(key)
        for key in ("processed_at_utc", "uidvalidity", "uid", "outcome")
    },
    "active_release": active_release,
}, ensure_ascii=False, sort_keys=True))
PY
REMOTE
```

Stop and report an operational failure if SSH fails, either service is absent, worker health is not healthy, the configured interval is not `300`, or the baseline cannot be read safely.
Do not remediate during UAT inspection.
Save the emitted `active_release` as the pre-transition identity only when the time is reliably pre-send and `transition_baseline_ready` is true.
Treat `(report_date, revision)` as one composite release identity because revision labels are scoped within each report date.
If readiness is false, a terminal receipt already exists or the manifest changed during the snapshot, so the current identity is not a valid pre-transition baseline.
Continue only to classify the correlated terminal receipt, and report an accepted result as inconclusive rather than claiming that the release changed.

## 2. Observe the new terminal intake and release state

The worker runs once when its service starts, then schedules cycles at a fixed 300-second monotonic rate without catch-up.
A message normally waits zero to 300 seconds for the next cycle, plus bounded IMAP retry, download, CUS validation, build, and release time.
Do not claim failure before one full 300-second interval and its processing time have elapsed after the send.
If the first post-send cycle opportunity has no new receipt, inspect after one further 300-second interval before reporting that the configured mailbox did not expose a new terminal message.

Run the following after a scheduled cycle opportunity.
The deployed logs are intentionally sanitized, and the receipt query emits only the terminal classification and release-relevant fields.

```bash
ssh -o BatchMode=yes luxeway-inventory-vps sh -s -- "$UAT_SINCE_UTC" <<'REMOTE'
set -eu
since=$1
cd /srv/luxeway-inventory-alert/compose-app
docker compose logs --no-color --since "$since" worker
docker compose exec -T worker python - "$since" <<'PY'
import json
import sys
from datetime import datetime
from pathlib import Path
from scripts.inventory_intake.config import load_config
from scripts.inventory_intake.storage import IntakeStorage

since = datetime.fromisoformat(sys.argv[1])
if since.tzinfo is None:
    raise SystemExit("UAT_SINCE_UTC must be timezone-aware")
config = load_config(Path("/etc/inventory-alert/intake.json"))
storage = IntakeStorage(config)
receipts = []
for path in storage.receipts_root.glob("*/*.json"):
    if not (path.parent.name.isdigit() and path.stem.isdigit()):
        continue
    receipt = storage.load_receipt(
        int(path.parent.name), int(path.stem), config.mailbox_id
    )
    if receipt is None:
        continue
    processed = datetime.fromisoformat(receipt["processed_at_utc"])
    if processed >= since:
        receipt_view = {
            key: receipt.get(key)
            for key in (
                "processed_at_utc", "uidvalidity", "uid", "outcome",
                "reason_codes", "report_date", "revision", "receive_date",
            )
        }
        if receipt["outcome"] in ("accepted", "duplicate"):
            manifest = storage.verify_revision(
                receipt["report_date"], receipt["revision"]
            )
            receipt_view["identity_facts"] = {
                "attachment_count": len(manifest["reports"]),
                "validation_facts": {
                    "report_date": manifest["period_contract"]["common_end_date"],
                    "periods_days": [
                        report["days"]
                        for report in manifest["reports"]
                    ],
                },
            }
            if receipt["outcome"] == "accepted":
                receipt_view["identity_facts"]["attachment_filenames"] = [
                    report["original_filename"]
                    for report in manifest["reports"]
                ]
        receipts.append(receipt_view)
status = storage.status()
release_status = [
    {
        "report_date": date_state["report_date"],
        "canonical": date_state["canonical"],
        "revisions": [
            {
                key: revision.get(key)
                for key in (
                    "revision", "intake", "build", "release",
                    "job_status", "active_reference", "canonical",
                )
            }
            for revision in date_state["revisions"]
        ],
    }
    for date_state in status["dates"]
]
print(json.dumps({
    "receipts": sorted(receipts, key=lambda item: item["processed_at_utc"]),
    "release_status": release_status,
}, ensure_ascii=False, sort_keys=True))
PY
REMOTE
```

Treat every post-baseline receipt as a candidate until its safe identity facts match the message-specific facts recorded from the captain.
Timing, an increasing UID, cycle proximity, outcome, and the presence of exactly one receipt are not identity evidence.
For `accepted`, use the receipt's report date and emitted attachment and validation facts.
For `duplicate`, use only the emitted report date, attachment count, and validation facts, which are invariant under report-set deduplication.
The accepted manifest's filenames belong to the original message and are intentionally not emitted for a duplicate replay.
If filenames are the only distinguishing facts recorded for a duplicate, attribution is unprovable and the result remains inconclusive.
For `rejected`, use the bounded inspection in section 3 when the reason alone is not message-specific.
An `ignored` receipt retains no safe message identity facts, so never attribute it to the captain's message from timing alone.
If a candidate lacks distinguishing identity evidence or conflicts with the recorded facts, keep observing through the second cycle opportunity instead of classifying it as the UAT result.
If no attributable receipt appears by then, or if several candidates remain plausible, report the UAT as inconclusive rather than guessing.
Classify the correlated receipt as follows.

- `accepted` means a new valid report set was committed.
  Require the matching date and revision to show `build=succeeded`, `release=published`, `job_status=succeeded`, and `active_reference=true` before calling the release successful.
  A new-mail pass also requires a valid pre-transition baseline and a final composite `(report_date, revision)` identity that differs from the saved identity.
- `duplicate` means the new UID carried an already accepted report-set identity.
  This is the expected idempotent result for the same valid content and must not create another revision or rebuild the release.
  It passes a deliberate duplicate test, but it does not pass a test intended to publish new data.
- `ignored` means the message was not a candidate, normally because the sender or decoded subject did not match the configured intake.
  Ignored mail has a receipt but no quarantine raw message.
  Distinguish the receipt as ignored, but do not turn it into the captain's UAT result without safe identity evidence.
- `rejected` means a candidate reached validation and was terminally quarantined.
  Use the private rejection metadata procedure below.
- No attributable receipt after two post-send cycle opportunities is a failed or inconclusive UAT, not acceptance.
  Report that the running worker exposed no safely attributable terminal message in its configured mailbox and do not query IMAP by another path.

One worker cycle can report an intake failure while safely leaving the previous release active.
Do not confuse an unchanged healthy page with acceptance of the new email.

## 3. Read a rejection reason safely

For a rejection, read only the newest post-baseline receipt and its integrity-checked `reason.json` through the deployed worker code.
This command hashes the raw file internally to validate quarantine integrity but never prints the raw message or its hash.

```bash
ssh -o BatchMode=yes luxeway-inventory-vps sh -s -- "$UAT_SINCE_UTC" <<'REMOTE'
set -eu
since=$1
cd /srv/luxeway-inventory-alert/compose-app
docker compose exec -T worker python - "$since" <<'PY'
import json
import sys
from datetime import datetime
from pathlib import Path
from scripts.inventory_intake.config import load_config
from scripts.inventory_intake.storage import IntakeStorage

since = datetime.fromisoformat(sys.argv[1])
config = load_config(Path("/etc/inventory-alert/intake.json"))
storage = IntakeStorage(config)
rejected = []
for path in storage.receipts_root.glob("*/*.json"):
    if not (path.parent.name.isdigit() and path.stem.isdigit()):
        continue
    receipt = storage.load_receipt(
        int(path.parent.name), int(path.stem), config.mailbox_id
    )
    if (
        receipt is not None
        and receipt["outcome"] == "rejected"
        and datetime.fromisoformat(receipt["processed_at_utc"]) >= since
    ):
        rejected.append(receipt)
if not rejected:
    raise SystemExit("no post-baseline rejected receipt")
receipt = max(rejected, key=lambda item: item["processed_at_utc"])
directory = (
    storage.quarantine_root
    / receipt["receive_date"]
    / receipt["quarantine_id"]
)
reason = storage._load_quarantine_entry(
    directory, expected_receive_date=receipt["receive_date"]
)
if reason["reason_codes"] != receipt["reason_codes"]:
    raise SystemExit("receipt and quarantine reason differ")
print(json.dumps({
    "processed_at_utc": receipt["processed_at_utc"],
    "uidvalidity": receipt["uidvalidity"],
    "uid": receipt["uid"],
    "outcome": receipt["outcome"],
    "reason_codes": reason["reason_codes"],
    "receive_date": reason["receive_date"],
    "message_bytes": reason["raw_message_bytes"],
}, ensure_ascii=False, sort_keys=True))
PY
REMOTE
```

Translate the reason code into plain language.
For example, `subject_report_date_mismatch` means the decoded subject date differs from the validated common CUS end date, while `cus_validation_failed` means the attachment set failed the project's CUS report contract.
Do not print exception text or speculate beyond the reason and validated facts.

### Optional bounded message inspection

Use the following only when the reason code alone cannot tell the captain what to correct.
It reads the integrity-checked quarantine entry in memory and emits only the sender, decoded subject, attachment count, attachment filenames, and validation facts.
It never emits body text or attachment payloads.
It serializes non-ASCII code points as JSON escapes so untrusted formatting controls cannot reorder the displayed evidence.

```bash
ssh -o BatchMode=yes luxeway-inventory-vps sh -s -- "$UAT_SINCE_UTC" <<'REMOTE'
set -eu
since=$1
cd /srv/luxeway-inventory-alert/compose-app
docker compose exec -T worker python - "$since" <<'PY'
import json
import sys
from datetime import datetime
from email import policy
from email.parser import BytesParser
from email.utils import getaddresses
from pathlib import Path
from scripts import build_webapp_db as builder
from scripts.inventory_intake.cli import validate_attachments
from scripts.inventory_intake.config import load_config
from scripts.inventory_intake.message import (
    MessageRejected,
    _normalized_address,
    _strict_decode,
    _subject_match,
    validate_message,
)
from scripts.inventory_intake.storage import IntakeStorage

since = datetime.fromisoformat(sys.argv[1])
config = load_config(Path("/etc/inventory-alert/intake.json"))
storage = IntakeStorage(config)
rejected = []
for path in storage.receipts_root.glob("*/*.json"):
    if not (path.parent.name.isdigit() and path.stem.isdigit()):
        continue
    receipt = storage.load_receipt(
        int(path.parent.name), int(path.stem), config.mailbox_id
    )
    if (
        receipt is not None
        and receipt["outcome"] == "rejected"
        and datetime.fromisoformat(receipt["processed_at_utc"]) >= since
    ):
        rejected.append(receipt)
if not rejected:
    raise SystemExit("no post-baseline rejected receipt")
receipt = max(rejected, key=lambda item: item["processed_at_utc"])
directory = (
    storage.quarantine_root
    / receipt["receive_date"]
    / receipt["quarantine_id"]
)
reason = storage._load_quarantine_entry(
    directory, expected_receive_date=receipt["receive_date"]
)
raw = (directory / "raw.eml").read_bytes()
message = BytesParser(policy=policy.default).parsebytes(raw)

sender = None
from_values = message.get_all("From", [])
if len(from_values) == 1:
    try:
        decoded_from = _strict_decode(str(from_values[0]), "From")
        addresses = getaddresses([decoded_from])
        if len(addresses) == 1 and addresses[0][1]:
            sender = _normalized_address(addresses[0][1])
    except MessageRejected:
        pass
subject = None
subject_values = message.get_all("Subject", [])
if len(subject_values) == 1:
    try:
        subject = _strict_decode(str(subject_values[0]), "Subject").strip()
    except MessageRejected:
        pass
attachments = [
    part
    for part in message.walk()
    if part.get_content_disposition() == "attachment"
]
allowed = {
    address.rsplit("@", 1)[0]
    + "@"
    + address.rsplit("@", 1)[1].encode("idna").decode("ascii").lower()
    for address in config.matching["sender_allow_list"]
}
subject_matches = False
subject_report_date = None
if subject is not None:
    subject_matches, parsed_date = _subject_match(subject, config)
    subject_report_date = parsed_date.isoformat() if parsed_date else None
facts = {
    "sender_allowlisted": sender in allowed if sender else False,
    "subject_pattern_matches": subject_matches,
    "subject_report_date": subject_report_date,
    "message_contract": "not_validated",
    "cus_report_set": "not_validated",
}
try:
    validated = validate_message(raw, None, config)
    facts["message_contract"] = "valid"
    try:
        reports, validation = validate_attachments(validated, config)
        facts["cus_report_set"] = "valid"
        facts["cus_report_date"] = validation.report_date
        facts["periods_days"] = [report.days for report in reports]
    except builder.BuildValidationError:
        facts["cus_report_set"] = "invalid"
except MessageRejected as error:
    facts["message_contract"] = "invalid"
    facts["message_validation_code"] = error.code
print(json.dumps({
    "outcome": receipt["outcome"],
    "reason_codes": reason["reason_codes"],
    "sender": sender,
    "decoded_subject": subject,
    "attachment_count": len(attachments),
    "attachment_filenames": [part.get_filename() for part in attachments],
    "validation_facts": facts,
}, ensure_ascii=True, sort_keys=True))
PY
REMOTE
```

If parsing or integrity validation fails, stop and report that the private evidence could not be inspected safely.
Do not fall back to `cat`, `grep`, `head`, `strings`, mail clients, or attachment extraction.

## 4. Verify the active stable page

Run this only after an accepted receipt reaches a successful active release state.
It derives the existing private route from Caddy without printing it, reads the release manifest through the exact stable page route, and compares that identity with the worker's active release.

```bash
ssh -o BatchMode=yes luxeway-inventory-vps 'set -eu
cd /srv/luxeway-inventory-alert/compose-app
worker_json=$(docker compose exec -T worker python - <<'"'"'PY'"'"'
import json
from pathlib import Path
manifest = json.loads(
    Path("/srv/releases/current/release-manifest.json").read_text(encoding="utf-8")
)
print(json.dumps({key: manifest[key] for key in ("report_date", "revision")}))
PY
)
site=$(awk '"'"'/^[^[:space:]#][^{}]* \{$/ {print $1; exit}'"'"' /etc/caddy/Caddyfile)
route=$(awk '"'"'
  $1 == "handle_path" {candidate = $2}
  $1 == "reverse_proxy" && $2 == "127.0.0.1:8888" && candidate != "" {
    sub(/\*$/, "", candidate)
    print candidate
    exit
  }
'"'"' /etc/caddy/Caddyfile)
case "$site" in *.*) ;; *) exit 2 ;; esac
case "$route" in /*/) ;; *) exit 2 ;; esac
page_status=$({
  printf '"'"'url = "https://%s%s"\n'"'"' "$site" "$route"
  printf '"'"'resolve = "%s:443:127.0.0.1"\n'"'"' "$site"
  printf '"'"'silent\nshow-error\noutput = "/dev/null"\nwrite-out = "%%{http_code}"\n'"'"'
} | curl --config -)
public_json=$({
  printf '"'"'url = "https://%s%srelease-manifest.json"\n'"'"' "$site" "$route"
  printf '"'"'resolve = "%s:443:127.0.0.1"\n'"'"' "$site"
  printf '"'"'silent\nshow-error\nfail\n'"'"'
} | curl --config -)
WORKER_JSON=$worker_json PUBLIC_JSON=$public_json PAGE_STATUS=$page_status python3 - <<'"'"'PY'"'"'
import json
import os
worker = json.loads(os.environ["WORKER_JSON"])
public = json.loads(os.environ["PUBLIC_JSON"])
public_identity = {key: public[key] for key in ("report_date", "revision")}
match = worker == public_identity and os.environ["PAGE_STATUS"] == "200"
print(json.dumps({
    "page_http_status": os.environ["PAGE_STATUS"],
    "worker_active": worker,
    "stable_page_active": public_identity,
    "match": match,
}, sort_keys=True))
raise SystemExit(0 if match else 1)
PY'
```

The stable page passes only when it returns HTTP 200, its report date and revision exactly match both the accepted receipt and the worker's active release, and its composite identity differs from the valid pre-transition baseline.
Never reveal the derived route in chat, notes, logs, or tracked files.

## 5. Report the UAT result

Give the captain one concise sanitized conclusion.

- Pass for new mail: state the accepted report date and revision and confirm that the composite identity changed from the valid pre-transition baseline and that build, publication, activation, and the stable page all match.
- Pass for a deliberate replay: state that the new mail was correctly classified as duplicate and caused no new revision or release.
- Inconclusive for an uncorrelated ignored receipt: state only that the configured mailbox recorded an ignored candidate but retained no safe evidence that attributes it to the captain's message.
- Fail for rejected mail: state the plain-language rejection reason and only the bounded facts needed to correct it, such as subject date versus validated CUS date or the attachment-count mismatch.
- Operational failure: state which read-only check could not be completed and that no production state was changed.

A rejected receipt is immutable and terminal for that mailbox UID.
If the captain says the rejected message is already processed, ask for a corrected new message and inspect the new UID after the next scheduled cycle opportunity.
Never try to reprocess the rejected UID, edit its receipt or quarantine, change mail flags, or mutate the message in place.
