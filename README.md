# One Control Plane, Many Workflows

![jobs](https://img.shields.io/badge/cron%20jobs-30%20%E2%86%92%2012-0A66C2)
![scripts](https://img.shields.io/badge/legacy%20scripts-44%20consolidated-0A66C2)
![config](https://img.shields.io/badge/config-10%20sheets%20%E2%86%92%201-2EA44F)
![offline](https://img.shields.io/badge/offline%20testable-yes-2EA44F)
![python](https://img.shields.io/badge/Python-pytest-3776AB?logo=python&logoColor=white)

Rebuilding **30 production cron jobs** (44 legacy scripts, two servers, 10 scattered spreadsheets) into
**12 validated programs** driven by a single control workbook, without merging the workflows themselves.

> Design write-up. The implementation belongs to my employer and is not published here.

---

## Results

| | Before | After |
|---|---|---|
| Scripts | 44 | **12 validated programs** |
| Config locations | 10 spreadsheets | **1 control workbook** |
| Testable without production | no | **yes, fully offline** |
| "What ran last night?" | read crontab and logs | **one run ledger** |
| Workflows merged | n/a | **none - deliberately** |

---

## The problem

Thirty scheduled jobs had grown organically under one person's account. Each had its own copy of "who gets
this report", its own idea of what a client is called, and its own output path. The spreadsheets that
configured them lived in ten different Drive files. Nobody could answer *"what runs tonight, for whom, and
did it work last time?"* without reading crontab and opening ten sheets.

The obvious fix — merge everything into one pipeline — is the wrong one. These workflows have genuinely
different cadences, owners and outputs. Merging them creates a single fragile thing where there were thirty
independent small ones.

## The rule

> **One control plane. Many workflows. Workflows are not merged.**

Centralise only the four things that were duplicated and inconsistent:

1. who is subscribed to what
2. what each account is called (one canonical name, aliases mapped)
3. where each output goes
4. what happened on the last run

Everything else stays local to its workflow.

## Architecture

```mermaid
flowchart TD
    CW["Control workbook<br/>(single file)"] --> SV{"Schema validation<br/>at parse time"}
    SV -- "invalid" --> FAIL["Fail loudly, nothing runs"]
    SV -- "valid" --> RES["Resolver<br/>canonical names, subscribers, destinations"]
    RES --> W1["Workflow A<br/>own cadence, own outputs"]
    RES --> W2["Workflow B"]
    RES --> W3["... 12 programs"]
    W1 & W2 & W3 --> LED[("Run ledger<br/>what ran, for whom, result")]

    subgraph TEST["Offline test mode"]
        FA["Fake marketplace APIs<br/>recorded fixtures"]
        FS["Filesystem stand-in<br/>for Drive and S3"]
        OB["Outbox<br/>instead of real mail"]
    end
    TEST -.-> W1 & W2 & W3
```

---

## What made it testable

The original scripts could only be tested in production, because they talked to real APIs, real Drive and
real mail. The rebuild runs **end to end on a laptop with no network and no credentials**:

- fake marketplace APIs returning recorded fixtures
- a filesystem stand-in for Drive and S3
- an **outbox** instead of real mail and messaging

Every change is now provable before it reaches a server. That single property, not the consolidation, is
what made the handover safe.

## Schema validation at the edge

The control workbook is validated before anything runs: required columns, types, canonical names resolved,
unknown subscribers rejected. A bad config fails at parse time instead of halfway through a run, after half
the emails have already gone out.

---

## What I would do differently

- **Capture the legacy crontab and scripts read-only on day one.** I did, and it saved me repeatedly. Worth
  stating as a rule rather than leaving to instinct.
- **Write the fixture recorder before the fakes.** I hand-wrote fixtures first and later replaced them with
  recorded ones.
- **Define the canonical-name mapping before touching code.** Half the bugs were two names for one account.

## Stack

`Python` `openpyxl` `schema validation` `pytest` `fake-cloud adapters` `cron + flock`
