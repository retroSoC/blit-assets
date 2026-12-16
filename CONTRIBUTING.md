# Contributing

Submit changes to governance through short-lived branches. Use English
`type: summary` titles. Check every commit for disallowed files and review
all rights before sharing drafts. Use protected squash merges.

1. Keep the master, consent records and backup private. Inspect exports
   for visible identifiers and embedded metadata. Obtain approval for each
   file and its public attribution before upload.
2. Use Blit's preparation tool on reviewed JPEG and PNG exports. Verify the
   incremental manifest, source hashes, attribution and license. The first
   batch uses version 1.0.0. Increment PATCH for additions or corrections.
3. With separate authorization create a draft against a reviewed main commit.
   Review the complete attachment list and digests. A maintainer publishes
   manually with immutable releases enabled. Never overwrite an asset.
4. Test anonymous downloads. Pin the exact tag and file URLs in Blit.
   Verify offline restoration and retain independent backups of each batch.
   For a withdrawal notify the editor, stop referencing the affected file
   and document the correction without rewriting history.

Publishing assets does not approve publication of the magazine.

## Repository settings

After the authorized initial push, confirm the default branch is main.
Keep only squash merges enabled and delete merged development heads.
Require the successful GitHub Actions check `blit-assets/verify` on an
up-to-date PR. Resolve conversations and block force pushes and deletions.
The proposed active ruleset is in `.github/main-ruleset.json`. Inspect
existing rules before applying it so an existing policy is preserved.

Before the first release, enable immutable releases in the repository
settings. Check both the live branch rules and immutability setting through
the GitHub API. The files in this repository document the intended settings.
They do not change server policy on their own. Leave Actions read-only
and keep upload credentials out of the workflow.
