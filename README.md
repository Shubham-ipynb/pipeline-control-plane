# One Control Plane, Many Workflows

Rebuilding **30 production cron jobs** (44 legacy scripts, two servers, 10 scattered spreadsheets) into
**12 validated programs** driven by a single control workbook — without merging the workflows themselves.

> Design write-up. The implementation belongs to my employer and is not published here.
>
> ---
>
> ## The problem
>
> Thirty scheduled jobs had grown organically under one person's account. Each one had its own copy of
> "who gets this report", its own idea of what a client is called, and its own output path. The spreadsheets
> that configured them lived in ten different Drive files. Nobody could answer "what runs tonight, for whom,
> and did it work last time?" without reading crontab and opening ten sheets.
>
> The obvious fix — merge everything into one pipeline — is the wrong one. These workflows have genuinely
> different cadences, owners and outputs. Merging them would create a single fragile thing where there were
> thirty independent small ones.
>
> ## The rule
>
> > **One control plane. Many workflows. Workflows are not merged.**
> >
> > Centralise only the four things that were duplicated and inconsistent:
> >
> > 1. Who is subscribed to what
> > 2. 2. What each account is called (one canonical name, aliases mapped)
> >    3. 3. Where each output goes
> >       4. 4. What happened on the last run
> >         
> >          5. Everything else stays local to its workflow.
> >         
> >       5. ## Architecture
> >    4. ```
  control workbook  ──►  schema validation  ──►  resolver
     (one file)                                      │
                                                        ├─► workflow A  (own cadence, own outputs)
                                                                                                           ├─► workflow B
                                                                                                                                                              └─► … 12 programs
                                                                                                                                                                                                                        │
                                                                                                                                                                                                                                                                run ledger ◄──────┘
                                                                                                                                                                                                                                                                ```
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                ## What made it testable
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                The original scripts could only be tested in production, because they talked to real APIs, real Drive and
                                                                                                                                                                                                                                                                real mail. The rebuild runs **end to end on a laptop with no network and no credentials**:
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                - fake marketplace APIs returning recorded fixtures
                                                                                                                                                                                                                                                                - a filesystem stand-in for Drive and S3
                                                                                                                                                                                                                                                                - an **outbox** instead of real mail and messaging
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                Every change is now provable before it reaches a server. That single property — not the consolidation —
                                                                                                                                                                                                                                                                is what made the handover safe.
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                ## Schema validation at the edge
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                The control workbook is validated before anything runs: required columns, types, canonical names resolved,
                                                                                                                                                                                                                                                                unknown subscribers rejected. A bad config fails loudly at parse time instead of halfway through a run,
                                                                                                                                                                                                                                                                after half the emails have gone out.
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                ## Results
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                | | Before | After |
                                                                                                                                                                                                                                                                |---|---|---|
                                                                                                                                                                                                                                                                | Scripts | 44 | 12 validated programs |
                                                                                                                                                                                                                                                                | Config locations | 10 sheets | 1 control workbook |
                                                                                                                                                                                                                                                                | Offline testable | no | yes, fully |
                                                                                                                                                                                                                                                                | "What ran last night?" | read crontab + logs | one ledger |
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                ## What I would do differently
                                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                - **Capture the legacy crontab and scripts read-only on day one** (I did this, and it saved me repeatedly —
                                                                                                                                                                                                                                                                  worth stating as a rule rather than an instinct).
                                                                                                                                                                                                                                                                  - **Write the fixture recorder before the fakes.** I hand-wrote fixtures first and later replaced them with
                                                                                                                                                                                                                                                                    recorded ones.
                                                                                                                                                                                                                                                                    - **Define the canonical-name mapping before touching code.** Half the bugs were two names for one account.
                                                                                                                                                                                                                                                                    
                                                                                                                                                                                                                                                                    ## Stack
                                                                                                                                                                                                                                                                    
                                                                                                                                                                                                                                                                    Python · openpyxl · schema validation · pytest · fake-cloud adapters · cron + flock
                                                                                                                                                                                                                                                                    
