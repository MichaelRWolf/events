# ApprovalTests.Python Mob

## Context

- Event: ApprovalTests.Python Mob
- Date: 2026-11-08
- Location: Remote (Zoom)
- Why I attended: Build the Python approval-tests reporter for AI agents while mobbing with Live Notes

## Links

- Registration:
- Agenda:
- Slides:
- Recordings: transcript.txt (this folder)
- Miro/Docs:

## People (no PII)

- Jay, Nitsan, Llewellyn, Diana, Jacqueline, Michael (first names only; no public links recorded yet)

## Learn

- Live Notes: agents act only on the requester's prompts unless told to listen to the whole room; shared-mic speakers get misattributed until "several people at this mic" is set.
- A human typist still matters: without one, the group lost attention and felt disconnected.
- Front-loaded reporters: Java has them (environment-variable and pit reporters); Python has neither a front-loaded mechanism nor a CI reporter. They block normal reporting in CI, during mutation testing, and in auto-approve modes.
- Tree shaking: the Java minimizer kept 143 of 400 files (about 25% smaller) and removed most third-party deps. Shared interfaces block deeper cuts, so dependencies stay.
- Software value is shifting from selling software toward the craft and service around it; several members are moving small tools to MIT.
- Too many windows split attention; a fixed layout with the same panels in the same place was proposed.
- EU Cyber Resilience Act raised as a looming compliance deadline of about one year.

## Decide

- Keep a human typist in the loop, for now.
- Front-loaded reporter, decision 1 of 3: add a front-loaded step to Python; leave the env-var reporter where it is.
- Agent mode stops launching the diff reporter; Claude reads the output instead.
- Agent output format: paths, approved-with command, and diff. Replaces the diff-only output in the native reporter.
- Front-loaded naming: match the other approval libraries now; rename everywhere later if a better name emerges.
- Commit the micro-feature doc separately from test code.

## Bond

- Shared frustration with the tooling led to candid check-ins; several members said they felt behind or lost.
- Jay and Diana had the most collaborative exchanges.
- Jacqueline raised a feature request for a closed-context version of a tool for work use.

## Do

- AI agent reporter micro-feature (Python): detects an AI agent by env var, then hands off to the native reporter. Markdown doc committed separately. Detection test passes; output test still failing.
- Essential page: tiny always-on-top status window showing the current step and talker/typer/next.
- Attention page and mob timer: status page with discussion notes and rotation.
- Side tools: retro mind map, Snacker, Diff PowerPoint, Java tree-shaking report.
- Front-loaded reporter draft: ready for review, not committed; duplication with the env-var reporter still open.

## References

- ApprovalTests.Java micro feature doc: <https://github.com/approvals/ApprovalTests.Java/blob/master/internal_documentation/micro_features/ai_agent_reporter.md> -- Java reference for the AI agent reporter micro feature
- Zoom -- video meeting platform used for the session
- Live Notes -- meeting transcription and agent tool used during the session
- Claude Code -- AI coding agent driving the implementation
- Devon -- editor the group opened the planning doc in; likely Devin, Cognition's agent-native IDE (transcription may be off; to confirm)
- VS Code -- code editor
- IntelliJ / JetBrains -- IDEs
- Discord -- chat app where the mind map image was pasted
- GitHub -- code hosting
- Beyond Compare -- file diff tool referenced in the diff-reporter discussion
- Apache Velocity -- Java template engine pulled in by the tree-shaking report
- Adobe Photoshop, Illustrator -- image design software discussed as subscription products
- Microsoft PowerPoint, Excel, Word -- office apps discussed; free open-source versions mentioned
- AutoCAD -- CAD software discussed as a subscription product
- Salesforce -- CRM software-as-a-service; example of large built-in feature sets
- Yelp -- context for Jacqueline's closed-context feature request
- Tessl -- sponsor of the AI Native Dev Conference
- AI Native Dev Conference -- conference where the attention-page idea originated
- Gastown -- Steve Yegge's open-source orchestrator for running many coding agents in parallel; built on Beads
- Beads -- Steve Yegge's git-backed issue tracker and agent-memory system; the base for Gastown
- Snacker, Essential, Diff PowerPoint, retro mind map -- my own tools built during or for the session

## My synthesis

- Themes:
- What changed in my thinking:
- What I want to share (public-safe):
