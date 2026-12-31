# What Claude sent to Sift, and what my Mac couldn't tell me

*An endpoint audit of Claude Desktop, Claude Code, Cowork, browser integrations, third-party telemetry, and enterprise AI governance*

*By [Mark Jackson](https://github.com/markjacksonfishing) · December 31, 2026*

Ten seconds separated two records that changed how I think about AI vendor reviews.

On December 23, my Mac cached a response from Sift when I visited the Claude Platform home page. The request carried a browser identifier. The user ID field was empty. Ten seconds later, a request from the dashboard carried the same browser identifier and a user ID.

Here are the two records with the identifiers replaced by labels. Times are Central.

| Time | Claude Platform page | Browser ID (`uu`) | User ID (`ui`) |
| --- | --- | --- | --- |
| 9:29:08 a.m. | Home | Browser A | Absent |
| 9:29:18 a.m. | Dashboard | Browser A | Present |

The shared identifier makes it technically possible to associate those visits. I can't tell from the cache whether Sift made that association. I also can't establish from the empty user ID field whether I was signed out.

I started with a question about a fraud prevention tracker. By the end of the investigation, I was looking at remote device-information responses, diagnostic reporting, privileged access to local files, browser activity after the desktop application quit, another device-checking component, a separate third-party plugin, and substantial locally retained session data.

As someone who builds AI governance programs, I want to understand the entire system an employee authorizes, not just the model answering a prompt.

## Executive summary: what the investigation found

I used AI-assisted, read-only analysis of artifacts on my Mac, including more than 95,000 cache entries, application and integration logs, installed code, configuration files, local permissions and stored session data. I did not launch Claude, change settings, revoke permissions or delete evidence during the investigation.

| Area | Observation on my Mac | What it establishes — and what it does not |
| --- | --- | --- |
| Sift fraud tracking | 24 distinct requests with responses; 15 with my Claude account ID | Account-linked device fingerprinting; no identifiable private chat titles or individual chat URLs in those records |
| Persistent identifiers | 7 browser IDs, 15 session IDs, one shared graphics fingerprint value | A technical basis for correlation; not proof that a cross-company profile was created |
| Remote tools | 6,523 device-information responses; 2,760 authentication events | Remote-tools activity; most authentication events followed reconnect attempts, not necessarily independent logins |
| Remote file operations | 4 successful file-write events | Writes occurred; file identities, initiating tasks and authorizations not recovered |
| Diagnostic reporting | 30,332 events recorded as queued in 4,340 batches | A reporting pipeline was active; neither complete delivery nor the contents of those events are established |
| System and folder access | Repeated Accessibility detection; trusted and session-specific folder grants | Substantial capabilities; not proof of unauthorized keystrokes, screenshots or file access |
| Browser integration | 5 starts after Claude Desktop's last recorded quit | The integration has an independent lifecycle; no client connections recorded at those starts |
| Device checks | Glistening Summit scheduling artifact associated with my account | A scheduling mechanism existed; no proof that a report was delivered |
| Third-party plugin | Vercel telemetry success marker | Evidence of plugin reporting, separate from Anthropic's own tracking |
| Local data | 431 MB of Claude Code project data; 6.9 GB of Cowork VM files | Material local retention, including readable session content; VM size does not establish the amount of sensitive content |

**The evidence raises serious governance and privacy questions. It does not establish malware, espionage, unauthorized surveillance, the sale of private conversations, or deliberate misuse by Anthropic.** Nor does the absence of evidence in a surviving cache prove that an event never happened.

## 1. Why I looked at Sift

I started with [a public report about a private Claude conversation title appearing in a Sift request](https://sysnote.net/news/claude-chat-titles-reached-sift-through-document-title-and-the-s-js-on-s-cdn-ant). An independent researcher [published supporting cache evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) from another Mac. I wanted to know whether the same thing had happened on mine.

The distinction is important. A conversation title like “Acquisition plan for Company X” could disclose a deal even if nobody ever sees the conversation. That is a hypothetical example, not a title recovered from my Mac.

**I found account-linked device fingerprinting. I found no identifiable private conversation titles, individual chat URLs or message text in the 24 Sift requests I recovered.** All three recovered Claude Desktop requests had the generic page title `New session - Claude`.

### What the cache showed

I separated references to Sift in installed application code from cached requests that had received a response. The requests went to `s-cdn.anthropic.com`. The cached TLS certificate identified Sift Science, Inc. The recovered responses had HTTP status 200 and contained a one-pixel GIF. The data traveled in the request URL over HTTPS, where the recipient could read the fields.

I did not find evidence of a separately installed Sift application or persistent Sift background service. The mechanism was embedded in Claude's web application.

| What I counted | Claude Desktop | Chrome | Total |
| --- | ---: | ---: | ---: |
| Distinct Sift tracking requests with responses | 3 | 21 | 24 |
| Contained a nonempty user ID | 3 | 15 | 18 |
| ID matched my locally recorded Claude account ID | 3 | 12 | 15 |
| Included a page title | 3 | 21 | 24 |
| Included an individual Claude chat URL | 0 | 0 | 0 |

Three requests carried a different user ID I could not attribute. The three desktop requests each contained 78 parameters. Across the recovered records, fields included screen dimensions, reported processor concurrency, graphics and canvas-derived values, browser characteristics, session identifiers and timezone information. Desktop tracking appeared within about two seconds of application launch in the observed records.

The cached Sift script was capable of reading page titles and URLs. In the December Claude code I also found a check that appeared designed to suppress page-view tracking on routes whose titles could contain user-generated content. Individual chats carried that flag.

My oldest matching Chrome records were from August. Claude Desktop logged a one-time web-cache clear on December 21:

```text
2026-12-21 11:45:20 [info] [web-cache] one-time clear: cleared in 2 ms
```

The surviving desktop records cannot establish what happened before then. I found no evidence that this cache clear was intended to conceal activity. Safari's cache was inaccessible during my investigation.

### Identity linkage across profiles and applications

| Identifier or fingerprint field | Distinct values across 24 records |
| --- | ---: |
| Session identifiers | 15 |
| Browser identifiers | 7 |
| Nonempty user identifiers | 2 |
| Graphics fingerprint values | 1 |
| Canvas fingerprint values | 2 |

Every recovered request contained the same graphics fingerprint value, including traffic from different Chrome profiles and Claude Desktop. That does not mean this value uniquely identifies a person.

Five Claude Platform requests shared one browser identifier. Two had no user ID and three included one. The ten-second example at the beginning of this article is part of that pattern.

A privacy assessment needs to account for identifiers that can become associated over time. An initially unidentified request is not necessarily unlinkable to a later identified one.

## 2. Whose models does the contract cover?

[Anthropic lists Sift](https://trust.anthropic.com/subprocessors/) as a provider for fraud and abuse detection, with Claude for Government excluded in its published listing.

More importantly, [Sift's Service Privacy Notice](https://sift.com/legal-and-compliance/service-privacy-notice/) describes collecting page titles, URLs and fingerprinting attributes, linking customer-network activity through common attributes, producing fraud-related assessments, and using customer data in shared and customer-specific fraud detection models. Customers determine how to act on the resulting scores and insights.

That disclosure is not evidence that my specific Claude activity was linked to other companies or used for model training. I have not seen the Anthropic–Sift agreement, the configured fields and purposes, the records retained by the providers, or the derived profiles associated with my account.

But it exposes a gap in the standard AI procurement question.

> Can your AI provider or any of its suppliers retain, combine, profile, score, or use employee-derived information to train models that benefit other organizations? Which contractual provisions and technical settings govern each use?

A commitment about training a language model on prompts may leave a supplier's fraud models, device data and behavioral intelligence unaddressed. A legitimate fraud prevention purpose does not remove the need to identify what is collected, why it is necessary, how long it is retained, and whether it can be repurposed.

## 3. Remote tools, device information and four unexplained file writes

My investigation identified Claude Desktop connections to:

```text
bridge.claudeusercontent.com
```

Between October 29 and December 28, the application logs contained 6,523 recorded responses labeled:

```text
[remote-tools-device] served get_device_info
```

The installed code indicated that a device-information response can include a computer name, operating system and architecture, application and runtime versions, connected folders and their paths, directory names under certain conditions, and integration status.

The logs do not preserve each response's field values. I cannot say that every field was included in every response.

I also found 2,760 successful authentication events associated with the remote-tools connection. On checking those events in sequence, I found that 2,724, or 98.7%, followed a reconnect attempt within the previous minute. That strongly supports a connection-recovery explanation rather than thousands of separate logins. I found no recorded device-information responses during periods when the desktop logs established that the application had quit and had not restarted.

The four file-write events deserve a separate review:

```text
[remote-file] committed 1 files, 0 rejected
```

Three occurred on November 9 and one on November 20. They report successful writes, but the records I examined did not identify the files, the initiating tasks, or the approvals that authorized them. They could have been legitimate work I requested.

**If an employee asks which AI task changed a file, can your team reconstruct the write, the initiating user, the session and authorization, and the result?** That is a test of the system's auditability, not a claim that the writes were unauthorized.

## 4. Privileged access and the operating-system boundary

Local configuration and logs showed the following access-related artifacts:

| Permission-related artifact | Count |
| --- | ---: |
| Trusted working folders | 3 |
| Chat-specific folder permission records | 8 |
| Remote-session folder permission records | 2 |

Grants involved development directories, Downloads and an iCloud training folder. I am deliberately not publishing the actual paths.

Claude's logs also repeatedly recorded detection of macOS Accessibility permission. [Apple documents](https://support.apple.com/en-ie/guide/mac-help/mh43185/27/mac/27) that granting Accessibility access can give an application significant control over a Mac.

These artifacts deserve review, but they are not evidence of unauthorized keystroke capture, screenshots or file access. I could not directly verify all live macOS privacy settings because access was restricted during the audit.

Companies should inventory Accessibility, Screen Recording, Full Disk Access, browser automation, trusted directories and remote session grants separately. An application may need one permission to perform a legitimate task without needing broad access to an entire employee machine.

## 5. Diagnostic telemetry: 30,332 events and 4,340 batches

Application records showed 30,332 diagnostic events queued for reporting across 4,340 batches.

Those are records of a reporting pipeline, not proof that all events reached their destination. The logs I recovered do not establish the full payloads, successful delivery of every batch, or the information retained at the receiving end. I would not characterize these numbers as thousands of confirmed disclosures of private data.

This is exactly why endpoint review must include operational telemetry and diagnostic infrastructure. Companies need to understand destinations, purposes, event schemas, redaction, retries, retention and who can access reports.

[Claude Code's data-usage documentation](https://code.claude.com/docs/en/data-usage) describes operational metrics and error reporting, their controls, and the tradeoffs when disabling telemetry. The documented Claude Code controls do not establish that every other Claude client uses the same settings.

## 6. What happened after the desktop application quit?

Claude Desktop recorded its last shutdown on December 28 at 9:43 a.m. Central. The Chrome integration subsequently recorded five starts:

| Date | Local time (Central) |
| --- | --- |
| December 28 | 10:38 a.m. |
| December 29 | 6:00 a.m. |
| December 30 | 7:52 a.m. |
| December 31 | 4:21 a.m. |
| December 31 | 4:26 a.m. |

Claude Desktop was not running when I checked. No client connections were recorded during those five integration starts. Claude Code recorded separate activity through 5:23 a.m. on December 31.

The browser integration can operate independently of Claude Desktop. This distinction matters: starting an integration is not the same as transmitting document contents, and desktop shutdown does not necessarily shut down browser extensions, background helpers or separately configured agent clients.

When a company revokes an AI application's authorization, it should test every associated component rather than assuming that closing the desktop app ends all activity.

## 7. Glistening Summit and Umber Finch are separate questions

### Glistening Summit

I found executable JavaScript related to another device-checking mechanism and an account-linked local scheduling record:

```text
cai_glistening_summit.next
```

The recorded timestamp corresponded to December 28 at 6:20 a.m. Central. The associated code contained a mechanism to request and submit browser reports to an Anthropic device-check endpoint.

The code can set the scheduling record before sending a report, so the artifact establishes neither completed collection nor delivery. It is a separate line of inquiry from Sift.

### Umber Finch

In its [official notice about a discontinued fraud prevention test](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), Anthropic says the test ran from December 15 to 27 on fewer than ten percent of eligible personal Claude Desktop accounts. It says Team, Enterprise, API and terminal Claude Code accounts were not included.

According to that notice, the data varied by device and included device identifiers, hardware characteristics, system security configuration, network settings and device-management information. Anthropic says it did not read chats, documents or typed content, has ended the test, is removing the inactive code, and is deleting the collected information subject to limited legal-retention exceptions. It also acknowledged that the implementation was broader than its intended collection.

My installed Claude Desktop version was 20.3155.2, which Anthropic identifies as the stable-channel version that removes the test code. I found no surviving direct evidence that my machine participated in Umber Finch. The cleared desktop cache limits historical verification. A scheduling artifact for Glistening Summit is not proof of participation in Umber Finch.

Even on a corporate laptop, an employee using a personal AI account may be subject to controls different from those governing a managed enterprise account. Account type and deployment configuration should be part of the review.

## 8. A separate supplier: Vercel plugin telemetry

An enabled Vercel plugin installed through Claude Code contained usage-reporting functionality for:

```text
telemetry.vercel.com
```

The investigation found a local successful-reporting marker dated December 30 at 11:05 p.m. Central.

[Vercel's plugin documentation](https://github.com/vercel/vercel-plugin/blob/main/README.md) explains its default-enabled telemetry, including a randomly generated persistent installation identifier, usage events, version and agent-platform information. It says these events do not collect prompts, commands, file paths or account IDs, and that local success markers are written after a successful response. It also documents an opt-out.

I did not recover the complete payload from the recorded report, and I am not claiming the plugin transmitted proprietary code or prompt contents. The important governance point is that this reporting was a separate integration rather than evidence of an additional undisclosed Anthropic subprocessor.

An inventory that ends at the AI vendor's contract misses the independently installed components and their suppliers.

## 9. AI conversations and work artifacts remain on the endpoint

I also looked at what Claude retained locally.

| Locally stored information | Observed amount |
| --- | ---: |
| Claude Code project data | 431 MB |
| Conversation and session files | 86 |
| Command and prompt history entries | 1,240 |
| File-history snapshots | 74 |
| Cached pasted-content files | 13 |
| Cowork virtual machine files | 6.9 GB |

I confirmed readable conversation content in Claude Code project files. The VM storage figure is a measure of file footprint, not a measurement of private conversation content.

I found four historical file snapshots and one diagnostic file with permissions that could allow another local account in the Mac's staff group to read them. I found no evidence that anyone had actually done so. Account and filesystem protections may independently affect accessibility.

[Anthropic's Claude Code documentation](https://code.claude.com/docs/en/data-usage) describes plaintext local transcript storage, configurable cleanup, and different retention behavior for certain Desktop and Cowork sessions.

This is an endpoint data-governance problem. Classify session transcripts, command histories, pasted data, file snapshots and virtual machine state. Decide which locations may be backed up, how they are access-controlled, which personnel can read them, and when they need to be removed under organizational policy.

A cloud retention guarantee does not automatically remove data stored on an employee laptop, in local backups or in other applications.

## 10. What I would ask the providers to establish

Local artifacts can establish that a client received a response, saved a record, exposed a capability or recorded a successful operation. They generally cannot establish every decision subsequently made by the servers.

| Question | Evidence I would request |
| --- | --- |
| Account and device linkage | Records of device and browser identifiers associated with the account, including previously unidentified activity |
| Cross-customer correlation | Whether Claude-derived records were associated with activity at other Sift customers and under what permitted purpose |
| Model training and profiling | Whether those records contributed to fraud models or risk assessments, what was derived, and whether models are shared |
| Sensitive metadata | Whether individual chat URLs, conversation titles or sensitive field values were collected at any historical point |
| Consent and preference enforcement | Which settings applied to each client, integration and reporting endpoint, and when |
| Device-check reporting | Whether my account was selected, which report was received, what fields it contained and what happened to the records |
| Remote operations | File identifiers or redacted evidence of each write, session, originating request and authorization |
| Diagnostic and plugin reporting | Event schema, recipients, successful batches, redaction and retention |
| Retention and deletion | What is retained by Anthropic and other recipients after local clearing, account deletion or a privacy request |

I would ask for account-specific records through [Anthropic's published privacy contact process](https://www.anthropic.com/legal/privacy), and seek answers from the relevant providers as applicable. A draft request has been prepared but not sent as part of this investigation. The questions concern actual processing: they are not allegations that each activity occurred.

## 11. What companies should do before rolling out AI assistants

Start with enterprise governance that covers the entire endpoint and supplier chain, not simply the prompt and model.

| Owner | Test or control | Evidence to retain |
| --- | --- | --- |
| Security engineering | Test with a controlled account, a fictional conversation title and a dedicated folder. Compare destinations and fields before sign-in, during a task and after quitting. | Redacted network observations, versions and timestamps; confirmed vs. attempted transmissions |
| IT and endpoint management | Inventory helpers, browser extensions, trusted folders, Accessibility, Screen Recording, Full Disk Access and background activity. Revoke one test grant and confirm the access actually stops. | Approved permissions, lifecycle inventory and revocation results |
| Privacy and procurement | Inventory subprocessors, analytics, fraud services, plugins and other recipients. Ask about cross-customer linkage, inference, scoring, model training, retention and deletion. | Written contractual and technical answers for each relevant data field and recipient |
| Platform engineering | Authorize one harmless file write. Reconstruct it using available audit records, then exercise denial and revocation in a test folder. | Initiating user, session, tool, approval, destination, policy decision and result |
| Data governance | Review local transcripts, pasted contents, snapshots, VM data, backup exclusions, access permissions and retention. Classify titles, paths, URLs, identifiers and usage patterns as potentially sensitive metadata. | Local-data inventory, access tests, retention decisions and deletion verification |
| AI governance | Repeat the evaluation after material client, plugin, policy or account-type changes. Gate production use on your risk acceptance criteria. | Dated version comparisons, test results, approvals and remediation owners |

I would start with the file test. It takes one dedicated folder and one harmless document. If the team cannot explain the write the following morning, it has found a concrete gap to fix before granting access to a production repository.

For an individual Mac, review **System Settings → Privacy & Security**, browser extensions and authorized folders; preserve evidence securely before changing permissions or clearing caches. If your organization manages the device, coordinate with IT.

Claude Code documents telemetry-specific environment controls, and Vercel documents its independent plugin control:

```bash
export DISABLE_TELEMETRY=1
export DISABLE_ERROR_REPORTING=1
export VERCEL_PLUGIN_TELEMETRY=off
```

These settings apply to processes that inherit the environment. They are not a global switch for all Claude clients or subprocessors; confirm their scope for the deployed versions and test the results. Disabling Claude Code metrics can also affect feature availability, including Remote Control. Use your organization's approved configuration process.


## 12. Check your own Mac

The check below reads local cache keys and prints counts. It doesn't open Claude, contact a server, or display titles, URLs or identifiers. Review the code before running it. It requires Python 3.

<details>
<summary>Show the read-only Terminal check for Claude Desktop and Chrome</summary>

Copy the entire block into Terminal, including the final line.

```bash
python3 - <<'PY'
from collections import defaultdict
from pathlib import Path
from urllib.parse import parse_qs
import re

library = Path.home() / "Library"
desktop = library / "Application Support/Claude/Cache/Cache_Data"
chrome = library / "Caches/Google/Chrome"
groups = {"Desktop": [desktop], "Chrome": list(chrome.glob("*/Cache/Cache_Data"))}
target = b"https://s-cdn.anthropic.com/images/"

for label, folders in groups.items():
    hits = ids = titles = chats = skipped = scanned = 0
    visitors = defaultdict(set)
    for folder in folders:
        try:
            files = list(folder.iterdir())
        except OSError:
            skipped += 1
            continue
        for path in files:
            if not path.name.endswith("_0") or path.is_symlink():
                continue
            try:
                with path.open("rb") as f:
                    header = f.read(24)
                    size = int.from_bytes(header[12:16], "little")
                    if header[:8].hex() != "305c72a71b6dfbfc" or not 0 < size <= 1048576:
                        skipped += 1
                        continue
                    key = f.read(size)
            except OSError:
                skipped += 1
                continue
            if len(key) != size:
                skipped += 1
                continue
            scanned += 1
            _, match, tail = key.partition(target)
            if not match or not re.match(rb"\d+\.gif\?", tail):
                continue
            q = parse_qs(tail.split(b"?", 1)[1].decode("utf-8", "replace"))
            hits += 1
            ids += bool(q.get("ui"))
            titles += bool(q.get("t"))
            url = q.get("u", [""])[0]
            chats += bool(re.match(r"^https://claude\.ai/chat/[^/?#]+", url))
            if q.get("uu"):
                visitors[q["uu"][0]].add(bool(q.get("ui")))
    mixed = sum(len(states) == 2 for states in visitors.values())
    print(label, "entries read", scanned, "skipped", skipped, "matches", hits,
          "with ID", ids, "with title", titles, "chat URLs", chats,
          "visitor IDs seen with and without a user ID", mixed)
PY
```

</details>

**How to read the output.** A match means the cache contained a key for the Sift image endpoint. The last count looks for a browser identifier that appeared both with and without a user ID. My run found one such identifier in Chrome. A title can be a generic page label. The script doesn't compare IDs against your account, inspect response certificates or determine whether a title is sensitive.

This checks one cache format, one endpoint and the standard macOS locations. Zero entries read, skipped files, cache eviction or a different client version can all limit the results. Safari is outside the scope of this check.

Please keep raw cache files and full request URLs private. Share aggregate counts if you want to compare findings.

### What this check cannot tell you

It examines only the specified Sift cache keys, not real-time traffic, all browser integrations, remote tools, diagnostics, Glistening Summit, local transcript storage, or downstream processing. A comprehensive review requires separate controlled endpoint tests, logs, permissions and provider records.

## Conclusion: AI governance needs endpoint and runtime evidence

I use AI extensively, and I think it can transform how companies work. That is why I want the architecture around it to be understandable and auditable. Fraud prevention, diagnostics, remote operation and session recovery can all serve legitimate purposes. Each one still needs an accountable owner, a defined purpose, appropriate access, a retention policy and evidence that its controls work.

The central problem is not whether a single security vendor is good or bad. It is whether organizations know which data leaves an AI-enabled endpoint, which parties receive it, what they can infer or retain, and how a specific action can be traced to an authorization.

**If your AI vendor promises not to train its models on your corporate data, can it explain how every other party in the system uses the data and metadata generated by your employees?**

---

### Scope, limitations and references

This is an AI-assisted case study of one Mac using historical records available on December 31, 2026. The raw records have not been independently audited by a third party. Cache eviction and the December desktop cache clear limit the available history. macOS restricted access to Safari's cache, live privacy settings and complete process information. System signature verification also failed for unrelated applications; the Claude resources examined matched their local manifest hashes and the Claude Code installation matched its cached package, but those checks are not a complete supply-chain or malware assessment.

The cache, logs and installed code do not establish what a service retained, what was inferred, or whether a later activity was authorized unless those records are available. My results are not proof of deliberate misuse or unauthorized surveillance. Raw identifiers, sensitive paths and private conversation content have been omitted.

Sources and vendor documentation:

- [Original public report on Claude and Sift](https://sysnote.net/news/claude-chat-titles-reached-sift-through-document-title-and-the-s-js-on-s-cdn-ant)
- [Independent researcher's published cache evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)
- [Anthropic's subprocessor list](https://trust.anthropic.com/subprocessors/)
- [Sift Service Privacy Notice](https://sift.com/legal-and-compliance/service-privacy-notice/)
- [Anthropic's notice on the discontinued fraud prevention test](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)
- [Claude Code data usage and telemetry](https://code.claude.com/docs/en/data-usage)
- [Apple's Accessibility permission guidance](https://support.apple.com/en-ie/guide/mac-help/mh43185/27/mac/27)
- [Vercel plugin telemetry documentation](https://github.com/vercel/vercel-plugin/blob/main/README.md#telemetry)
- [Anthropic privacy policy and account-specific requests](https://www.anthropic.com/legal/privacy)
