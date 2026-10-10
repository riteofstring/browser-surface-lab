# Development dependency security assessments

Reviewed 2026-10-10 by Codex. The exact-version assessment in
`.code-polishy.json` expires on 2026-10-31. Scanner findings remain visible.

## source-map-js 1.2.1: GHSA-68fv-2mgg-jv7q

The lockfile resolves `source-map-js@1.2.1` only through `postcss@8.5.26`,
which belongs to the Vite build toolchain. The
[advisory](https://github.com/advisories/GHSA-68fv-2mgg-jv7q) concerns the
unbounded generated-line loop in `SourceNode.fromStringWithSourceMap` when
processing a malicious indexed source map.

The published PostCSS 8.5.26 archive was verified against its lockfile
integrity before inspection. Its `lib/input.js`, `lib/previous-map.js` and
`lib/map-generator.js` use `SourceMapConsumer` and `SourceMapGenerator`.
None of its JavaScript modules calls SourceNode. Repository source and
scripts also have no SourceNode caller. The vulnerable API is therefore
unreachable, rather than merely considered safe because it is a development
dependency. Build inputs come from checked-in source and locked dependencies;
the lab does not expose a service accepting uploaded source maps.

Retain the aged, unaffected version. Source-map-js 1.2.2 was published on
2026-09-30 and clears the 30-day admission window on 2026-10-30. Complete an
intentional dependency update or renew this assessment with current evidence
by 2026-10-31. Reassess immediately if the resolved callers or versions change,
or a new source-map API is enabled. Remove the assessment when the affected
version leaves the graph, then review, install frozen without scripts and
verify the fixture build and browser behavior.
