# Q-Alchemy

Prepare quantum states, compress circuits, simulate measurements, extract amplitudes and check whether
a workload is feasible on a classical computer. The Claude and ChatGPT plugins connect to the same
[Q-Alchemy portal](https://portal.q-alchemy.com).

## Get started

For professional or institutional use, sign up in the portal with email, Google or GitHub.
Once your email is verified, you can start two runs in any 24 hours, one at a time.
You can connect without an invitation.

In [Connected agents](https://portal.q-alchemy.com/settings/agents), choose **Request 10 runs a day**
to use the higher allowance immediately during review. Recent runs still count. If the request is
declined, you keep your results and return to your usual allowance. You can earn two extra daily
runs once by completing the short questionnaire or confirming a newsletter subscription where
available. Your assistants share the same balance.

For a direct connection in Claude or ChatGPT, add the remote MCP server
`https://portal.q-alchemy.com/mcp` and choose OAuth with automatic client registration.
If you already installed the plugin, use its Connect button instead.

Connect Q-Alchemy in your assistant and approve the permissions you want to use. Ask “How many
Q-Alchemy runs do I have left?” to check the connection without spending a run. Then try “Prepare
the Bell state [1, 0, 0, 1] and show me the circuit.” You can ask the other assistant to retrieve
that run by ID when both use the same account.

## Install from this repository

In Claude Code run `/plugin install q-alchemy --marketplace data-cybernetics/q-alchemy-plugins`.
For Codex, run these commands in a terminal.

```sh
codex plugin marketplace add data-cybernetics/q-alchemy-plugins
codex plugin add q-alchemy@q-alchemy
```

## Data and access

The service receives the states, circuits and settings you submit. Use only data you have permission
to share. A state preparation or analysis uses one run from your shared allowance, even if you
cancel it. Disconnect an assistant in the portal under Settings → Connected agents.

## Real IBM hardware

Ask “Compare my IBM processors and propose the two circuits for this gradient, 256 shots
each.” Your assistant picks a processor. Refresh machines in Credentials for recent data.
Open the private Q-Alchemy link within 15 minutes. Check the requesting app, processor
and circuits, choose your own or an assigned IBM token, and check compiled depths.
You can approve or decline the complete set. Never paste a token into chat.

Each distinct shot count needs one IBM job. The proposal and depth check use no runs. Approval spends one run per circuit and can
use IBM RU or incur charges even if the job times out or is cancelled. Only the requesting
connection can retrieve the results through the connector. A later iteration requires
fresh approval.

[Documentation](https://q-alchemy.com/docs/) · [Support](https://q-alchemy.com/contact) ·
[Privacy](https://q-alchemy.com/privacy) · [Terms](https://q-alchemy.com/terms)
