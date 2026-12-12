# DropForge

**Direct Mac-to-R2 sharing with explicit transfer state.**

DropForge is a private native Mac menu-bar uploader for a user's own Cloudflare R2 storage. The application transfers files directly, then provides a sharing link without a separate application relay server.

## The problem

Large deliverables need understandable progress and recovery. Interrupted uploads, stale configuration and deletion of the wrong object can cause more trouble than a failed transfer alone.

## Engineering focus

The documented implementation includes signed direct uploads, multipart checkpoints, explicit resume with remote-part reconciliation, bounded retries, history and a bucket browser. Saved non-secret configuration is paired with versioned Keychain credentials. Deletion requires confirmation and exact-object checks rather than assuming an old listing is still authoritative.

## Recorded state

The public product page describes the private working build and labels automatic expiration setup, additional link modes and broader release readiness as unfinished. Unlisted public links are not private access controls.

DropForge is the independent implementation. The earlier Dropper assessment repository is not included or represented as original work.

[Public product page](https://dropforge.tfraley-ai.chatgpt.site/)

[Back to the full catalog](../README.md)
