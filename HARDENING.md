<!-- markdownlint-disable -->

# Hardening Report: github-community-projects--stale-repos/v9.0.19

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github-community-projects--stale-repos/v9.0.19** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml runs.image points to a mutable tag, not a SHA digest: `image: "docker://ghcr.io/github-community-projects/stale_repos:v9"`. Pin it to a digest, for example `docker://ghcr.io/github-community-projects/stale_repos@sha256:<digest> # v9`.

Locations:

- `action.yml:10`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b5f0579..ebd8d9c 100644
--- a/action.yml
+++ b/action.yml
@@ -7,7 +7,7 @@ outputs:
     description: "Inactive Repos in the organization"
 runs:
   using: "docker"
-  image: "docker://ghcr.io/github-community-projects/stale_repos:v9"
+  image: "docker://ghcr.io/github-community-projects/stale_repos:v9@sha256:d1b04c72bf19a22a2dec012420b05bb4e666fdba88ad69d8853a255cdc5089ca"
 branding:
   icon: "check-square"
   color: "white"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml by digest and kept the docker:// scheme. The value is now docker://ghcr.io/github-community-projects/stale_repos:v9.0.19@sha256:d1b04c72bf19a22a2dec012420b05bb4e666fdba88ad69d8853a255cdc5089ca. This is the same digest the previous harden used. I checked it with a registry lookup, which matched it to the v9.0.19 tag. The floating v9 tag now points to a different, newer image (sha256:b259f6c3...), so I wrote the tag as v9.0.19 to match the digest and this upstream release.

