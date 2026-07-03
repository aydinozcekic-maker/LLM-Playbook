# Publish to GitHub

Use these steps after reviewing the content and choosing a repository name.

## Option 1: GitHub Website

1. Create a new repository on GitHub.
2. Upload all files from this folder.
3. Set the repository description:

   `Practical AI and LLM compliance playbook for companies implementing AI systems.`

4. Add topics:

   `ai`, `llm`, `compliance`, `governance`, `risk-management`, `privacy`, `security`, `eu-ai-act`, `nist-ai-rmf`, `iso-42001`

5. Enable Issues.
6. Enable Discussions if you want longer community conversations.
7. Pin the implementation checklist in the README or repository sidebar.

## Option 2: Command Line

From inside the repository folder:

```bash
git init
git add .
git commit -m "Initial AI and LLM compliance playbook"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ai-llm-compliance-playbook.git
git push -u origin main
```

## Recommended GitHub Settings

- Require pull request review before merging.
- Protect the `main` branch.
- Use issue labels for `rule-update`, `jurisdiction`, `security`, `privacy`, `good-practice`, and `needs-review`.
- Require source links for rule changes.
- Add maintainers with legal, privacy, security, and AI engineering experience.

