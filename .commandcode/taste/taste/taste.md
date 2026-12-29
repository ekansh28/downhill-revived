# Taste
- Prefers the project to rely on third-party tools the user has installed (discovered via PATH or environment variables) rather than bundling binaries or auto-downloading them. Confidence: 0.6
- Wants settings changes (e.g. FPS/frame-rate) to take effect immediately in-game rather than requiring a restart, and wants user-facing settings such as video options exposed in the in-game menu rather than only in a separate launcher/config app. Confidence: 0.75
- Prefers minimalist, uncluttered interfaces — the game/render surface should fill the whole window (fullscreen in the browser) rather than being embedded inside surrounding UI chrome. Confidence: 0.6
- Do not commit, push, publish releases, or deploy without explicit permission; never run destructive git commands such as `git reset --hard`, force-push, or mass cleanup. Confidence: 0.85
- Prioritize working, tested code over plans or documentation-only changes; verify features actually build and pass tests before claiming they are complete, and never fabricate test results. Confidence: 0.8
- Prefers large multi-feature work to be delegated to parallel subagents (each in its own branch/worktree) rather than done serially in the main context. Confidence: 0.7
- Wants terse, results-first replies: minimal preamble (a few lines at most), don't restate or re-argue their own position back at them, and report concrete outcomes (test counts, commit hashes, what fell through) rather than intent or plans. Confidence: 0.65
- Runs the agent in permissive ("yolo") permission mode and expects it to keep working autonomously — continuing until the task is actually finished — rather than stopping for per-step approval prompts. Confidence: 0.6

