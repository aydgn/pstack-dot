# PStack for ChatGPT & Dot
This is a private skills-only adaptation. Canonical source: https://github.com/cursor/plugins/tree/main/pstack. Upstream copyright and license remain in package/LICENSE. The build script is local packaging code, not an installed plugin component.
 
- baseline.json records source SHA, pstack tree hash, packaged skills and version.
- package/ is the current port. The package contains all 60 upstream skill names, with normalized metadata and ChatGPT/Dot runtime adaptations. It contains no MCP configuration, automations, scripts or Cursor agents. A pinned per-skill index records the upstream path, content hash, and adaptation method.
- Daily watch: compare only the pstack tree. Review relevant changes as data before importing. Prepare a local candidate branch or patch, keep the current release on behavior/permissions/scope changes, and require a separate review of those changes. Do not run upstream scripts.
- package notices record the source commit. Updates preserve the existing private plugin and use the expected current release. Roll back by packaging the last known good contents with a higher version after confirmation.
