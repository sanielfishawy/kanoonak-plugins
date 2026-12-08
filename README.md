# Kanoonak

Kanoonak adds one authenticated casework lifecycle to your AI app for Egyptian labor cases and Economic Court civil cases at first instance and on appeal, plus family affairs cases on appeal. It also adds an independently usable Egyptian legal-research skill. Both use your own private Kanoonak account through the stable remote service at https://mcp.kanoonak.com/mcp.

Kanoonak looks for approved exemplars that fit the proceeding and the judge’s chosen outcome. If no suitable exemplar is available, drafting can continue using the case record, reviewed law, and the judge’s choice.

To find books by author, ask “Which books by Sanhouri do you have?” You can also ask Kanoonak to search a topic within that author’s books. Kanoonak uses the verified author credits in its current collection and tells you which books it searched when coverage is partial.

## Install

1. Open **Plugins**, choose **Add marketplace**, and enter `https://github.com/sanielfishawy/kanoonak-plugins` as **Source**.
2. Set **Git ref** to `main`, leave **Sparse paths** empty, and add the marketplace.
3. Install **Kanoonak** and complete Kanoonak sign-in when prompted. If sign-in is cancelled, retry it from the installed connection; repository access alone does not grant access to any case.
4. Fully quit and reopen Codex, then open a fresh task.
5. Confirm that exactly two Kanoonak skills—`casework` and `legal-research`—and one `kanoonak` MCP connection are available.
6. For the installation check, invoke only `kanoonak_ping`. Do not open or upload a real case.

If **Add marketplace** reports `program not found` while cloning, Codex could not find Git. Install Git for Windows, fully quit and reopen Codex, and retry the same Plugins UI steps. A GitHub account is not required for this public marketplace.

## Identity and privacy

Each user signs in separately. A dedicated identity is isolated, so cases belonging to another identity may not appear. Before any future real-data use, capture and MCP must resolve to the same identity.

> Privacy notice: Installing Kanoonak does not grant access to case data. Each
> user signs in separately. Do not upload a real case until the capture
> experience displays the approved privacy and retention notice and records
> your acknowledgment.

## Update

This marketplace tracks `main`. To receive an update, fully quit and reopen Codex, then open a fresh task and check the loaded Kanoonak version and inventory there. An existing task may retain the version it loaded. No update button is expected. Kanoonak also checks the exact plugin/server compatibility at the start of work; if it reports a mismatch, complete the same quit-and-reopen step before trying again.

If the version is still old after a complete restart and a fresh task, use this last-resort recovery: remove and re-add the same marketplace with the Source, Git ref, and empty Sparse paths shown above; reinstall Kanoonak. Sign in again when prompted. Removing or reinstalling the plugin does not delete Kanoonak case data.

## Remove

Uninstalling the plugin removes the local plugin. It does not delete Kanoonak case data, and it is not promised to revoke or forget OAuth state. Connection and sign-out management are separate.

Product information is available at https://kanoonak.com.

The public plugin contains instructions and connection metadata only. It does not contain a private exemplar index, private rulings, case files, or the legal corpus; authenticated tools retrieve authorized live material when the workflow needs it.
