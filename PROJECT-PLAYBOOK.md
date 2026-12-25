# From idea to demo day

```text
Issue → Branch → PR → Review
          ↑              │
          └── Revisions ─┤
                         ↓
           Demo day ← Release
```

1. **Issue.** Search for the idea first. If it’s new, use the [task template](.github/ISSUE_TEMPLATE/task.md) to describe who needs it and how to tell when it works. Comment to claim it before starting.

   Example for #8 — a new member can find this guide from the README and follow an idea all the way to a demo.

2. **Branch.** Fork the repository and create a branch from the latest `main`. Start its name with the issue number, like `8-project-playbook`. Make the change, check it against the issue’s “Done when” list and push the branch to your fork.

3. **Pull request.** Open a PR into the club’s `main`. Use the [PR template](.github/pull_request_template.md) to explain what changed, why it helps and how you tested it. Link the issue in the description with `Closes #8`, substituting your issue number.

4. **Review.** Ask a club lead or another member to review. If they request changes, push fixes to the same branch, rerun the checks and reply in the PR. Wait for at least one club review before merging.

5. **Release.** Agree with the lead on what to publish and when. Check the merged change where people will use it. For this guide, follow the link from `main` and open both templates. Share the link and a short note explaining what members can now do.

6. **Demo day.** Start with the problem in the issue. Show the released change meeting the “Done when” criteria, then invite someone to try it. Record any follow-up as a new issue.
