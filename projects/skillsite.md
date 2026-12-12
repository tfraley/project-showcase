# SkillSite

**A reviewed library of portable agent workflows.**

SkillSite publishes approved editions of user-authored Skills without treating a private local workflow as automatically safe to share.

## The problem

A useful instruction package may contain machine paths, account assumptions, private tools and app-specific dependencies. Sharing the source folder verbatim can expose information and produce an unusable installation for someone else.

## Engineering focus

The project uses an explicit publication registry, selected runtime files, recipient setup questions, placeholders, per-file fingerprints and deterministic ZIP packaging. Output is rescanned after adaptation. A packaging failure leaves the previous release pointer intact rather than publishing a partial update.

The source library remains read-only during packaging. The public catalog and downloads are separate from protected owner mutations.

## Recorded state

The reviewed handoff records a public catalog of 20 approved packages and leaves recurring update automation unimplemented. That is a dated checkpoint, not a claim that every private Skill is public or that this portfolio grants permission to publish more.

No canonical private Skills, blocked-package inventory, admin records or personal setup values are included.

[Public Skill library](https://skillsite-library.tfraley-ai.chatgpt.site/)

[Back to the full catalog](../README.md)
