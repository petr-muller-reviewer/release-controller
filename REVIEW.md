---
pr: openshift/release-controller#773
title: "Eliminate oc --image-for calls and narrow semaphore scope"
head_sha: c05975aa09e5ecf4c0984582f2904fcf6ecf8358
base: main
reviewed_at: 2026-06-09T11:22:19Z
verdict: approve
---

## Findings

### [should-fix] Stale interface doc comment for ImageReferenceForComponent
- where: `pkg/release-controller/release_info.go:361-362`
- concern: The ReleaseInfo interface comment still says "via oc adm release info --image-for" but the implementation no longer uses that flag. Should match the updated ExecReleaseInfo method comment.
- excerpt: |
    // ImageReferenceForComponent resolves a component tag (e.g. rhel-coreos) to a pull spec via oc adm release info --image-for.

### [should-fix] No unit test for imageRefFromReleaseJSON
- where: `pkg/release-controller/machine_os_tags.go:35-50`
- concern: New function handling component lookup with error cases (missing component, empty ref) has no test. Adjacent `machineOSStreamsFromReleaseJSON` is tested. Easy to cover with synthetic JSON.

### [nit] Split var declaration for self-referencing cache lacks explanation
- where: `pkg/release-controller/release_info.go:67-68`
- concern: The `var cache *groupcache.Group; cache = groupcache.NewGroup(...)` split is necessary because the getter closure now calls `cache.Get()` recursively (for `imagefor` and `machineosstreams` cases). A one-line comment would prevent a future reader from collapsing it back to `:=`.
- excerpt: |
    var cache *groupcache.Group
    cache = groupcache.NewGroup("release", size, groupcache.GetterFunc(func(ctx context.Context, key string, sink groupcache.Sink) error {

## Checked
- Semaphore narrowing is symmetric between API handler (http.go) and HTML path (node_image.go)
- `imageRefFromReleaseJSON` correctly uses `From.Name` which is the canonical source for component pullspecs in release JSON
- `streamEntry` in the API handler correctly embeds `APINodeImageStream` and only exposes the public fields in the result
- `ExecReleaseInfo.RpmListForStream` internal call to `ImageReferenceForComponent` still works (heavier full-JSON fetch replaces lightweight --image-for, but only on cache miss)
- Context cancellation checks preserved in both call sites
- Build passes, existing tests pass

## Open questions
- The `ExecReleaseInfo.ImageReferenceForComponent` now fetches full release JSON (`-o json`) instead of the lightweight `--image-for` output. This only matters on uncached `ExecReleaseInfo` calls (e.g. from within `RpmListForStream`'s groupcache getter). Was this tradeoff considered, or is it acceptable because the JSON is typically already fetched for other reasons?
