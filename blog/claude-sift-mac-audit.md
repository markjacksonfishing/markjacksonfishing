# What Claude sent to Sift, and what my Mac couldn't tell me

*By [Mark Jackson](https://github.com/markjacksonfishing) · December 31, 2026*

Ten seconds separated the two records that changed how I think about AI vendor reviews.

On December 23, my Mac cached a response from Sift when I visited the Claude Platform home page. The request carried a browser identifier. The user ID field was empty. Ten seconds later, a request from the dashboard carried the same browser identifier and a user ID.

Here are the two records with the identifiers replaced by labels. Times are Central.

| Time | Claude Platform page | Browser ID (`uu`) | User ID (`ui`) |
| --- | --- | --- | --- |
| 9:29:08 a.m. | Home | Browser A | Absent |
| 9:29:18 a.m. | Dashboard | Browser A | Present |

The shared identifier makes it possible to associate those two visits. I can't tell from the cache whether Sift made that association. I also can't tell from an empty user ID field whether I was signed out.

As someone who builds AI governance programs, I want to know what happens to those two records after they leave the laptop. That's a question I would put in front of any company rolling out an AI assistant.

## Why I looked

I started with [a public report about a private Claude conversation title appearing in a Sift request](https://sysnote.net/news/claude-chat-titles-reached-sift-through-document-title-and-the-s-js-on-s-cdn-ant). I wanted to know whether the same thing had happened on my Mac.

**I found account-linked device fingerprinting. I found no private conversation titles, individual chat URLs or message text in the 24 Sift requests I recovered.**

That distinction matters. A title like “Acquisition plan for Company X” could disclose a deal even if nobody ever sees the conversation. That's a hypothetical example. The title on all three of my Claude Desktop requests was simply `New session - Claude`.

## What the cache showed

I used AI-assisted analysis to examine the local HTTP caches for Claude Desktop and three Chrome profiles. I separated references to Sift in application code from cached requests that had received a response.

The requests went to `s-cdn.anthropic.com`. The cached TLS certificate identified Sift Science, Inc. Each response had HTTP status 200 and contained a one-pixel GIF. The information traveled in the request URL. HTTPS encrypted it in transit, and the receiving service could read the fields.

| What I counted | Claude Desktop | Chrome | Total |
| --- | ---: | ---: | ---: |
| Distinct Sift tracking requests with responses | 3 | 21 | 24 |
| Contained a nonempty user ID | 3 | 15 | 18 |
| ID matched my locally recorded Claude account ID | 3 | 12 | 15 |
| Included a page title | 3 | 21 | 24 |
| Included an individual Claude chat URL | 0 | 0 | 0 |

Three requests carried a different ID that I couldn't attribute. All 24 included screen dimensions, reported processor concurrency, and values derived from graphics hardware and browser canvas rendering. A matching graphics value alone can't uniquely identify a person.

The cached Sift script read the page title and URL. I also found a check in the December Claude code that appeared designed to suppress Sift page views on routes where the title could contain user content. Individual chats carried that flag.

My oldest matching Chrome records were from August. Claude Desktop logged a one-time web cache clear on December 21. The surviving desktop records tell me very little about what happened before then. The clear itself gives me no reason to infer concealment.

## Whose models does the contract cover?

[Anthropic lists Sift](https://trust.anthropic.com/subprocessors/) as a provider for fraud and abuse detection. [Sift's Service Privacy Notice](https://sift.com/legal-and-compliance/service-privacy-notice/) describes linking attributes across customers, assessing fraud risk and training fraud detection models that serve multiple customers.

Those are Sift's general practices. I haven't seen the agreement between Anthropic and Sift. I have no evidence that my Claude activity was matched to activity at another company or used to train a shared model.

That gap changes the question I'd ask in procurement.

> For each service provider that receives our employees' data, which fields can it retain, combine with other customers' data or use to train its own models? Please show us the contract terms and technical settings that govern those uses.

A commitment covering prompts and an AI vendor's language models can leave device data and a supplier's fraud models unaddressed. I want the answer for both.

## The number I nearly misread

The desktop logs contained **2,760 authentication events** for a remote tools connection. I went back through the events in order. In 2,724 cases, or 98.7%, a reconnect attempt appeared in the previous minute. That pattern is consistent with a client recovering its connection. I wouldn't describe those events as thousands of separate logins.

The same logs recorded 6,523 responses to `get_device_info`. The installed code can return a device name, software versions and connected folder paths. The logs didn't preserve the contents of each response. I found no such entries between a recorded app quit and the next recorded start.

The four file writes in the remote tools logs are the records I'd most like to reconcile. Three occurred on November 9 and one on November 20. The entries report successful writes, but they don't identify the files or the approvals that led to them. They could have been work I requested.

**If an employee asks which task changed a file, can your team trace that write back to a session and its authorization?**

## Three other places I'd check

- **Device checks.** I found an account-linked scheduling record for Glistening Summit. The cached code can set that record before sending a report, so the timestamp cannot establish delivery. I found no evidence that my Mac participated in [Anthropic's separate Umber Finch test](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude).
- **Plugins.** An enabled Vercel plugin had a local marker that its code writes after a successful usage report. [Vercel documents the fields and opt-out](https://github.com/vercel/vercel-plugin/blob/main/README.md). An inventory limited to the AI vendor would have missed this recipient.
- **Local storage.** I found readable session content in Claude Code's project files. [Anthropic documents local transcript storage](https://code.claude.com/docs/en/data-usage). That puts laptop access, backups and retention periods in scope for an AI review.

## What I'd ask a company to do before rollout

| Owner | Test | Evidence to keep |
| --- | --- | --- |
| Security engineering | Use a test account, a fictional chat title and a dedicated folder. Compare activity before sign-in, during a task and after quitting. | A redacted list of destinations and fields, with client versions and timestamps |
| IT | Review browser extensions, trusted folders, Accessibility permissions and background helpers. Revoke one test grant and verify that access stops. | The approved permissions and the result of the revocation test |
| Privacy and procurement | Ask each provider about identifiers, cross-customer matching, model training, retention and deletion. | Written answers tied to the relevant contract terms |
| Platform engineering | Have the assistant write a harmless test file, then reconstruct the operation using only the available audit records. | The initiating user, session, approval, destination and result |
| AI governance | Repeat those tests after a material client, plugin or policy change. | A dated comparison showing what changed and who reviewed it |

I'd start with the file test. It takes one folder and one harmless document. If the team can't explain that write the following morning, it has a concrete gap to fix before granting access to a production repository.

## Check your own Mac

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

---

*This is a case study of one Mac. I haven't established unauthorized access or deliberate misuse. The questions about downstream use require records from the providers. [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy) explains how to request account-specific information.*
