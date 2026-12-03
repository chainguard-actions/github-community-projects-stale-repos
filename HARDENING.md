<!-- markdownlint-disable -->

# Hardening Report: github-community-projects--stale-repos/v9.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github-community-projects--stale-repos/v9.1.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action, and its runs.image uses a changeable tag instead of a SHA digest: `image: "docker://ghcr.io/github-community-projects/stale_repos:v9"`. Pin it to an @sha256:<digest> reference.

Locations:

- `action.yml:10`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index b5f0579..f426ccd 100644
--- a/action.yml
+++ b/action.yml
@@ -7,7 +7,7 @@ outputs:
     description: "Inactive Repos in the organization"
 runs:
   using: "docker"
-  image: "docker://ghcr.io/github-community-projects/stale_repos:v9"
+  image: "docker://ghcr.io/github-community-projects/stale_repos:v9@sha256:b259f6c3d90e6e29c7d9a0644f4bf7b4004f51e08184cb3f834e98dc56de5745"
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

Pinned runs.image to docker://ghcr.io/github-community-projects/stale_repos:v9@sha256:b259f6c3d90e6e29c7d9a0644f4bf7b4004f51e08184cb3f834e98dc56de5745, keeping the docker:// scheme and the tag inline. The digest is the same as the v9.1.1 tag's, and it matches the previous harden.

