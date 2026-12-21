---
description: Start the buddy's brain UI — search, graph and timeline over your memories and past work — on a loopback port, and print its URL.
argument-hint: "[port]"
allowed-tools: Bash
---

Start the buddy brain UI and give the user its URL. The port is `$ARGUMENTS` if
that is a number from 1 to 65535, otherwise 8787.

1. **Check whether it is already up.** Run
   `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:<port>/`. A `200`
   means a brain UI is already serving there: give the URL and stop. Any other
   answer from a listening process means the port belongs to something else —
   say so, and suggest `/dragon-dev-buddy:serve <another port>`; do not start a
   second server on top of it.

2. **Start it in the background**, from the same package and version range the
   pack's MCP server runs, so the UI reads the brain that server writes:

   ```sh
   npx -y -p 'github:DragonSecurity/buddy-mcp#semver:^2' buddy serve --port <port>
   ```

   Run it as a background task — `serve` does not exit on its own, and a
   foreground call would hold the session until it timed out. The first run
   fetches the package, so allow it several seconds.

3. **Confirm it answers** by repeating the check from step 1 until it returns
   `200` or about 30 seconds have passed. If it never does, show the task's
   output: a `Could not listen` line names the port problem.

4. **Report** in two lines: the URL, `http://127.0.0.1:<port>/`, and that it is
   read-only, bound to loopback, and runs until the task is stopped or the
   session ends.
