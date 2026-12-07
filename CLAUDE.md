# QA SessionLab — instructions for Claude

## Purpose

QA SessionLab is a Chromium extension for testing the same website with multiple isolated sessions in one Chrome profile. A session can represent a role or account such as Admin or Customer. A session name is only a label: each account must actually sign in. A session tab is opened through the extension; a regular tab uses the normal Chrome profile. Switching between roles normally means switching between their session tabs, not switching Chrome profiles.

The optional MCP bridge lets an AI client operate the extension. It does not install the extension, create accounts, supply credentials, or automatically configure an MCP client. Use manual extension controls when MCP is unavailable. Explain this distinction to the user when useful.

## Setup and connection

1. Use Node.js 22 (`.nvmrc`; the project requires Node >=20). From the repository root run `npm ci` and `npm run build`. In Chrome open `chrome://extensions`, enable Developer mode, choose Load unpacked, and select this repository's `dist/` directory. After a rebuild, reload the extension there.
2. In the extension side panel open Settings → AI control and make sure it is enabled. The default port is 17321. The MCP server and extension must use the same port.
3. Register the MCP server with Claude Code, replacing the example path with the absolute path to the actual checkout:

   ```sh
   claude mcp add qa-sessionlab -- node /absolute/path/to/session-box/tools/mcp/qsl-mcp.mjs
   ```

   If a non-default port is configured in the extension, add `-e QSL_PORT=<port>` before `--`. This server communicates with the client over stdio; let the MCP client launch it rather than running a second instance on the same port. Restart or reconnect the client as necessary and verify the extension shows Connected. Do not ask for `QSL_TOKEN`: this implementation does not use one. Other MCP clients need their own stdio server configuration using the same Node command and optional environment variable.
4. Discover the tools exposed by the client and call `qsl_status`. Check `qsl_list_sessions` and `qsl_list_tabs` before creating anything. If tools are missing, distinguish MCP registration problems from extension connection problems. A waiting status can mean the client has not started the server, the port differs, or the extension has not connected yet. Report actual errors; do not claim a connection without checking.

The bridge listens on `127.0.0.1` without authentication. Local programs can impersonate a peer and gain browser control while AI control is enabled. Treat the machine as a trusted environment; advise disabling AI control when it is not needed. Never claim the bridge is token-protected.

## Testing workflow

- Establish the target URL, requested roles, and expected behavior from the user's request. Ask only for information needed to proceed; do not invent credentials or claim to have logged in. Use user-provided test accounts and pause for the user when MFA, CAPTCHA, or interactive sign-in requires them. Avoid displaying or storing passwords, cookies, or session state in reports.
- Reuse appropriate existing sessions if available. Otherwise use `qsl_create_session` with a distinct name per role, then `qsl_open` with that session and URL. Retain the returned `tabId`. A session name is not proof of identity: check the page after login to establish which account is active.
- Use `qsl_read_page` to inspect the current page and its interactive elements; then use `qsl_click`, `qsl_type`, and `qsl_wait_for` as needed. Prefer specific selectors or unambiguous visible text. Check the returned result, page URL, and content after actions. Do not assume a successful call means the intended action succeeded.
- For role comparison, use `qsl_compare_roles` on an explicit URL and list of signed-in sessions. It opens tabs and returns page text and interactive elements; `closeTabs: true` closes those new comparison tabs afterward. Compare observed behavior to the expected permissions. Hidden UI alone does not prove the server enforces authorization; a server-side check requires an independently authorized test and actual evidence.
- Use `qsl_open_matrix` for side-by-side manual inspection, `qsl_screenshot` for visual evidence, and `qsl_start_recording` / `qsl_stop_recording` for reproduction steps and captured errors. Confirm evidence corresponds to the intended tab and role.
- Report the tested URL, roles, actions, expected and observed results, evidence, and any untested or inconclusive cases. Distinguish a product defect from a setup or session-isolation limitation. Do not claim success from tool availability alone.
- Preserve existing user sessions and tabs. Clearing or deleting a session, restoring snapshots, closing unrelated tabs, submitting forms that change data, or making other consequential changes requires the user's authorization in the task context. Do not export cookies or storage unless needed and authorized.

## MCP tools

The current schemas returned by the MCP client are authoritative. Source: `tools/mcp/qsl-mcp.mjs`.

| Task | Tools |
| --- | --- |
| Check connection and inventory | `qsl_status`, `qsl_list_sessions`, `qsl_list_tabs` |
| Manage sessions | `qsl_create_session`, `qsl_update_session`, `qsl_delete_session`, `qsl_clear_session` |
| Open and navigate | `qsl_open`, `qsl_navigate`, `qsl_reload`, `qsl_close_tab` |
| Inspect and interact | `qsl_read_page`, `qsl_click`, `qsl_type`, `qsl_wait_for`, `qsl_screenshot` |
| Compare roles | `qsl_compare_roles`, `qsl_open_matrix` |
| Session data | `qsl_get_cookies`, `qsl_snapshot`, `qsl_list_snapshots`, `qsl_restore_snapshot`, `qsl_export_storage_state`, `qsl_import_storage_state` |
| Test data and bug reports | `qsl_fill_form`, `qsl_start_recording`, `qsl_stop_recording` |

## Limitations and development

Isolation is implemented by the extension, not native Chrome profiles. Strict CSP can prevent worker storage isolation; HTTP Basic Auth is shared between tabs; an immediate API request after an XHR login can encounter a race and may need a reload. Service worker handling can affect the site. See the README's known limitations and `docs/ARCHITECTURE.md`; verify against the code if documentation is stale. Do not promise complete isolation for every website.

Source lives in `src/`; MCP server in `tools/mcp/qsl-mcp.mjs`; integration test in `e2e/mcp.mjs`. For changes, use `npm run typecheck`, `npm test`, and `npm run build` as appropriate. Run `npm run e2e:mcp` for bridge changes; it requires Playwright Chromium (`npx playwright install chromium`). The end-to-end test launches its own browser and local fixture; it does not verify the user's actual Chrome installation. Preserve user changes and report what was actually tested.
