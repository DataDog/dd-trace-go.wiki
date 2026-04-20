# Gardening

## What is gardening?

"Gardening" in open source projects refers to the background maintenance tasks done to keep the project healthy & growing & nice looking.

This details how the dd-trace-go team performs "gardening" on the dd-trace-go repository.

## Gardening Tasks

Before doing any gardening work, especially on the issue tracker, remember to familiarize yourself with the issues life-cycle, described here: [Handling Issues - Issue States](https://github.com/DataDog/dd-trace-go/wiki/Handling-Issues-(Go-Tracer)#issue-states).

### Fix red

Look at the badges on the [README.md](https://github.com/DataDog/dd-trace-go#readme) and investigate any test failures on the main branch. Forward failures in other teams' tests to them via #guild-dd-trace-go

### Triage new issues

Look at the [untriaged issues](https://github.com/DataDog/dd-trace-go/issues?q=is%3Aopen+is%3Aissue+-label%3Aprofiler+-label%3Aappsec+-label%3Aneeds-fix+-label%3Afixed+-label%3Aquestion+-label%3Aproposal+-label%3Aproposal%2Faccepted+-label%3Aproposal%2Frejected+-label%3Ascheduled+-label%3Adone+-label%3Aapm%3Aecosystem+-label%3Atracer+).

While triaging the issue:

* is it a duplicate? Close it, moving to `done` state & leave an appropriate [comment from a template](https://github.com/DataDog/dd-trace-go/wiki/%5BDraft%5D-Handling-Issues-(Go-Tracer)#done). 
* is the subject the correct format?
  * If it is a bug, the title should start with the package path and a colon: "net/http: fix crash in Server during foo operation".
  * If it is a proposal, the title should be "proposal: [brief description of the proposed feature]".
* What team does this work belong to?
  * apply one of the team labels.

When the issue has been triaged, if the work is for the `tracer` team, add an appropriate label per https://github.com/DataDog/dd-trace-go/wiki/Handling-Issues-(Go-Tracer)#issue-states to mark it as such.

### Waiting For Info
[Link](https://github.com/DataDog/dd-trace-go/issues?q=is%3Aopen+is%3Aissue+label%3Atracer+label%3Awaiting-for-info)

Find issues that [are in state `waiting-for-info`](https://github.com/DataDog/dd-trace-go/issues?q=is%3Aopen+is%3Aissue+label%3Atracer+label%3Awaiting-for-info) and ping them, remove the label if there have been replies, or close issues that have not received a reply in 3 months or more. You do not have to respond to the new info. We can do that later. Merely removing the `waiting-for-info` label is enough.

### Questions
[Link](https://github.com/DataDog/dd-trace-go/issues?q=is%3Aopen+is%3Aissue+label%3Atracer+label%3Aquestion+-label%3Awaiting-for-info)

Find issues that are questions without the `waiting-for-info` label and answer them, shifting them to either `waiting-for-info` or `done` as appropriate.

### Needs Investigation
[Link](https://github.com/DataDog/dd-trace-go/issues?q=is%3Aopen+is%3Aissue+label%3Atracer+label%3Aneeds-investigation+-label%3Awaiting-for-info)

Find issues that are in the `needs-investigation` state (without the `waiting-for-info` label) and decide if it is valid, and what kind of issue (bug, proposal, question) it is. Issues should be moved out of this state according to the [guidelines here](https://github.com/DataDog/dd-trace-go/wiki/%5BDraft%5D-Handling-Issues-(Go-Tracer)#needs-investigation)

### Finished Issues
[Link](https://github.com/DataDog/dd-trace-go/issues?q=is%3Aopen+is%3Aissue+label%3Atracer+label%3Aproposal%2Frejected%2Cdone%2Cfixed)

Any issues in the `proposal/rejected`, `done`, or `fixed` states which are not closed should be closed with a comment such as one of the templates in the [Handling Issues](https://github.com/DataDog/dd-trace-go/wiki/%5BDraft%5D-Handling-Issues-(Go-Tracer)) doc.

