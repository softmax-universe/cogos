Submit the current task for review and wrap up the session.

## Steps

1. Run [`/submit`](submit.md) for this task. If submission is blocked, report why and keep the session open.
2. Print a session summary with the PR link and status:
    - List the key things accomplished (commits made, features added, bugs fixed, deployments done)
    - Keep it concise — bullet points, not paragraphs
3. Rename the conversation to a short descriptive title reflecting what was done (e.g. "Fix cogtainer status + dashboard deploy")
4. Reset the cmux workspace name by running: `cmux rename-workspace "$(basename "$PWD")"`
5. Use the AskUserQuestion tool to ask: "Press Enter to clear, or type 'n' to keep working"
    - If the response is empty or anything other than "n"/"no": use the Skill tool to invoke the "clear" skill
    - If the response is "n" or "no": stop and let the user continue working

