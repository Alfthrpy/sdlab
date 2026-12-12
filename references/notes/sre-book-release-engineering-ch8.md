---
source: sre-book-release-engineering-ch8
read_by: agent
date: 2026-12-12
sections_read: ["The Role of a Release Engineer", "Philosophy (self-service, high velocity, hermetic builds, policy enforcement)", "Continuous Build and Deployment (building, branching, testing, packaging, Rapid, deployment)", "Configuration Management", "Conclusions"]
---

# Notes: Site Reliability Engineering, Chapter 8: Release Engineering

> Notes are in English and in your own words. Read in full on 2026-12-12 as raw HTML fetched with curl and converted to text (whole chapter, about 22,000 characters; figure seen only as a caption). The chapter describes Google's internal tools (Blaze, Rapid, MPM, Sisyphus, Borg), which learners cannot use; only the principles carry over.

## Key points

- (Intro) Reliable services need reliable release processes: binaries and configuration should be built in a repeatable, automated way, and changes to the process should be intentional. Release engineers define best practices and tools; SREs and release engineers work together on canarying, pushing without interruption, and rolling back.
- (Philosophy, self-service) Teams run their own releases using shared tooling; releases are mostly automatic and only need people when something goes wrong.
- (Philosophy, high velocity) Frequent releases mean fewer changes per release, which makes testing and troubleshooting easier. Some teams build hourly and choose which build to ship; others push every build that passes all tests ("push on green").
- (Philosophy, hermetic builds) The same revision built on different machines must give the same result, so builds depend only on pinned versions of tools and libraries, not on whatever is installed on the build host. To fix an old release, rebuild at the same revision and add only the specific fixes ("cherry picking").
- (Philosophy, policies) Who may approve changes, create a release, deploy, or alter build configuration is controlled; nearly every change needs code review; each release gets an automatic report of the changes in it, which helps SREs when troubleshooting.
- (Branching, Testing) Releases are cut from a branch off mainline, fixes go to mainline first and are cherry-picked into the branch, so the exact contents of a release are known. Tests are rerun on the release branch with an audit trail, because after cherry picks the branch may contain code that exists nowhere on mainline.
- (Packaging, Rapid) Packages are named, versioned by hash, signed, and carry labels such as dev, canary, production; moving a label to a new package changes what installers of that label get. Release workflows are defined in configuration files and run on production infrastructure.
- (Deployment) The rollout is matched to risk: pre-production may push automatically every hour; large user-facing services start in one cluster and expand exponentially; sensitive infrastructure may roll out over several days across regions. A canary deployment (a few production jobs) happens after system tests.
- (Configuration Management) Config changes are a source of instability, so they get the same discipline. Four models are described: config at mainline head (simple, but the checked-in and running config can drift apart), config files bundled with the binary package (one thing to install, but tightly coupled), separate "configuration packages" versioned like binaries (change config without rebuilding the binary), and config read from an external store for values that change while the program runs.
- (Conclusions) The practices apply to any size of company; define the release process even if it cannot be fully automated, and start release engineering at the beginning of a project because retrofitting is more expensive.

## Citable numbers & facts

No numbers in this chapter that need citing; it is a description of practice.

## Relevant to concepts

- `safe-deploys`, `progressive-rollout`: rollout matched to risk (one cluster, then exponential expansion), canary labels, rollback; compare `sre-workbook-canarying-releases-ch16`.
- `immutable-artifacts`, `reproducible-builds`: hermetic builds and versioned, signed packages.
- `config-changes-as-deploys`: why config deserves the same review and rollout as code; compare `sre-book-managing-critical-state-ch23` and the config chapters if registered.
- Release engineering as the answer to "deploy feels risky" in Unit 6 (the trigger), alongside blue/green and feature toggles.

## Warnings

- Google's tools and monorepo assumptions (a single source repository, a custom build system) do not map directly to a small team; the chapter admits custom tools were built because off-the-shelf ones did not scale to Google.
- No tracing or observability content here; the chapter is about building and shipping software. It is useful for Unit 6 only on the release side.
- License CC BY-NC-ND 4.0: no derivatives; rewrite and make original examples.
