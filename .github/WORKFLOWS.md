# Fork workflows

This fork builds the Linux x86_64 binary consumed by the personal site's
`build.sh`. Version-tag pushes (`v*.*.*`) create the existing GNU/Linux release
archive, retaining its filename and build provenance. Windows, macOS, ARM,
musl and container publication are omitted to avoid unused release builds.
Existing published releases are unaffected.

Build & Test runs on relevant pushes to master and pull requests, or manually
from the Actions page. It checks Rust formatting, builds and tests the workspace,
runs Python unit tests, and builds the documentation on Linux. New commits
cancel obsolete checks for the same branch or pull request. Path filters skip
changes outside the source, fixtures, scripts and documentation inputs.

The manual `benchmark_smoke` option also runs the release workload correctness
smoke and official upstream regression comparison, with binary metadata and
uploaded benchmark evidence. It is off by default to avoid repeated downloads
and long benchmark runs on ordinary pushes. Release tags independently check formatting, Rust tests and Python tests,
then compare the exact release binary with freshly verified official upstream
on tiny 8-page and 48-page newspaper fixtures before publishing an archive.
Comparison failures prevent publication; evidence is uploaded even on failure.
These smoke samples check correctness and are not a performance guarantee.

The upstream Zola website deployment workflow is removed. Deployment of the
personal website belongs to its containing repository and is unaffected.

GitHub may disable inherited workflows in a fork until its owner clicks
“I understand my workflows, go ahead and enable them” on the Actions page.
Review these workflows before enabling them. Editing these files does not
change that GitHub setting. If GitHub instead displays an explicit instruction
to contact Support, that separate restriction requires GitHub's assistance.
