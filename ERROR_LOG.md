# Error Log

<!-- - YYYY-MM-DD | what happened | cause | what fixed it -->
- 2026-12-14 | first commit rejected: ruff format rewrote Python code blocks inside docs/week1/*.md | ruff 0.17 formats markdown files by default | restored lesson files from originals, added extend-exclude = ["docs"] to [tool.ruff]
- 2026-12-14 | gh repo create --push failed: Permission denied (publickey) | gh defaults to SSH and no SSH key is registered with GitHub | switched origin to HTTPS and pushed using the gh token as credential helper
