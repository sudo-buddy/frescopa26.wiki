# Contextual Experimentation with DA and Experience Workspace

This guide connects Adobe's production Contextual Experimentation UI to an
AEM Edge Delivery Services site authored in Document Authoring (DA).
The UI runs in the Experience Workspace tool panel and reads the site's
existing experimentation runtime.

Installing the integration does **not** create, publish, activate, or stop an
experiment. Use a dedicated test page and obtain authorization before changing
content or experiment state.

## Prerequisites

| Requirement | What to verify |
|---|---|
| AEM site and repository | The site's preview URL works and AEM Code Sync can deploy repository code. |
| DA content | You can sign in to DA and open the site's pages in Experience Workspace. |
| Experimentation runtime | The site already loads a compatible Adobe experimentation engine and exposes genuine configuration. |
| Adobe entitlement | Your Adobe IMS organization is authorized for contextual experimentation and its production backend. |
| GitHub permissions | You can deploy a feature branch and follow the repository's review process. |

For a new site, first follow the [AEM developer tutorial](https://www.aem.live/developer/tutorial).
If it has no experimentation runtime, install/configure the runtime as a
separate prerequisite using the current
[Adobe experimentation documentation](https://github.com/adobe/aem-experimentation).
The upstream branch is `main`, not the retired `v2` branch.

Do not replace a site's working runtime, commerce configuration, language data,
or editor integration merely to add this UI.

## 1. Identify the site and branch

From the site repository:

```sh
gh repo view --json nameWithOwner --jq .nameWithOwner
git branch --show-current
git status --short
```

Use the actual owner, repository, branch, and page path throughout this guide.
Prefer lowercase, hyphenated feature-branch names that work in preview hostnames.

| Environment | URL pattern |
|---|---|
| AEM preview | `https://{branch}--{repo}--{owner}.aem.page/{page}` |
| Production | `https://main--{repo}--{owner}.aem.live/{page}` |
| DA preview origin | `https://{branch}--{repo}--{owner}.preview.da.live` |
| Feature workspace | `https://da.live/canvas?ref={branch}#/{owner}/{repo}/{page}` |
| Main workspace | `https://da.live/canvas#/{owner}/{repo}/{page}` |

For this repository, the normal main workspace is:

https://da.live/canvas#/sudo-buddy/frescopa26/index

The existing dedicated test page is `/experimentatiion-e2e`; that spelling is
intentional because it is the actual saved path.

**Branches isolate code, not authored content.** DA content and published pages
can be shared across code branches. A feature branch is not a private content
sandbox.

## 2. Install or port the DA UI integration

The integration is already present on this repository's main branch.
When porting it to another site, reconcile these files with the target's
existing conventions:

| File | Purpose |
|---|---|
| `tools/plugins/contextual-experimentation/contextual-experimentation.html` | DA panel entry point and connection form |
| `tools/plugins/contextual-experimentation/contextual-experimentation.js` | DA SDK initialization and hosted-MFE adapter |
| `tools/plugins/contextual-experimentation/contextual-experimentation.css` | Panel styling |
| `tools/plugins/contextual-experimentation/context.js` | Page context, organization persistence, message validation, navigation, and MFE URL |
| `scripts/experimentation-channel.js` | Same-origin, page/session-scoped preview transport |
| `scripts/experimentation-preview.js` | Genuine runtime configuration and highlight/clear requests |
| `scripts/experiment-loader.js` | Existing engine loading and DA preview detection |
| `scripts/scripts.js` | Conditional preview-bridge bootstrap after page/runtime loading |

Port only the directly needed changes to existing loader/entry-point files.
Do not overwrite their unrelated functionality or copy the vendored engine
when it is already installed. Preserve licenses and do not modify `scripts/aem.js`.

The reusable agent workflow is:

https://github.com/sudo-buddy/frescopa26/blob/main/.github/skills/da-contextual-experimentation/SKILL.md

It provides instructions, not an automatic installation or a bundled copy of
the production MFE.

## 3. Set the correct production hostname

Review the production hostname used by the adapter in `scripts/scripts.js`.
For this repository it is:

```text
main--frescopa26--sudo-buddy.aem.live
```

For another site, use its actual production hostname or custom domain.
Keep the site's valid runtime options, fragment decoration, consent integration,
and eager/lazy loading behavior.

Do not use an upstream repository's hostname simply because its code was copied.
The upstream UI-only proposal
[markszulc/frescopa26#47](https://github.com/markszulc/frescopa26/pull/47)
targets a different owner; this fork retains its own production context.

## 4. Deploy and verify the code

Commit and push the feature branch, then wait for AEM Code Sync.
Verify the actual deployed assets, not only a successful Git push.

For this repository, run:

```sh
node --test tests/scripts/experimentation.test.mjs tests/scripts/quick-edit.test.mjs
npm run lint
npx eslint tests/scripts/experimentation.test.mjs tests/scripts/quick-edit.test.mjs
npx stylelint "tools/plugins/contextual-experimentation/*.css"
git diff --check
```

Other repositories may have different documented test commands.

Check that the panel HTML, preview bridge, existing engine, and baseline
scripts/styles are available on the feature branch. Compare decompressed
deployed assets with source if deployment appears stale.

The standalone panel URL is:

```text
https://{branch}--{repo}--{owner}.aem.page/tools/plugins/contextual-experimentation/contextual-experimentation.html
```

Opening it as a top-level page is not a DA integration test: it intentionally
requires the Experience Workspace host.

## 5. Register the panel in DA

Open:

```text
https://da.live/config#/{owner}/{repo}
```

In the site's `library` sheet, add this row:

| title | path |
|---|---|
| Contextual Experimentation | `/tools/plugins/contextual-experimentation/contextual-experimentation.html` |

Preserve every existing row and column. Leave the new row's other optional
fields blank unless the site explicitly needs them. Use the configuration UI's
supported save action and verify the entry persists.

This repository's configuration page is:

https://da.live/config#/sudo-buddy/frescopa26

The panel is already registered here; avoid duplicate entries.

## 6. Open the panel in Experience Workspace

1. Open the page's feature workspace URL.
2. Choose **Layout** or **Split view** so the WYSIWYG preview iframe exists.
3. Open **Panels** (or the older tool selector) and select **Contextual Experimentation**. If this pins a tab, select that tab to open it.
4. On first use, confirm the connection form displays the expected site, page, and branch.
5. Enter an entitled Adobe IMS organization ID and select **Open experimentation**. Updated builds reopen automatically with the remembered organization and current DA session.

Automatic opening is introduced in
[sudo-buddy/frescopa26#5](https://github.com/sudo-buddy/frescopa26/pull/5).
Until it is merged and deployed, test it with `ref=auto-open-ce-in-da`.
Older deployments prefill the organization but still require selecting
**Open experimentation**.

The organization ID must end in `@AdobeOrg` and use the organization's actual
identifier. Do not copy a placeholder value or put identifiers/credentials in
site source.

The plugin and preview must use the **same deployed origin and branch**.
Do not mix a local plugin with a deployed preview. `ref=local` alone does not
prove that both frames run compatible local code.

DA's iframes can live in Shadow DOM; `window.parent.frames.length` can be zero
even when the preview and panel are visible. The shared BroadcastChannel avoids
depending on sibling-frame enumeration.

## 7. Authentication and remembered organization

The guest SDK at `https://da.live/nx/utils/sdk.js` supplies the signed-in DA
session context and its in-memory token. The hosted UI is Adobe's production MFE:

```text
https://experience.adobe.com/solutions/ExpSuccess-aem-experimentation-mfe/static-assets/resources/ue.html
```

The adapter passes the supported context in the MFE's URL fragment.
It does not store tokens or place them in query strings.

Only valid submitted organization IDs are remembered under
`da:contextual-experimentation:ims-org` in origin-scoped localStorage.
On builds with the automatic-opening update, reopening the panel uses the
remembered organization and the current DA session without a connection click.
The form remains available for first use or connection failure. Select
**Change Adobe organization** to return to the form and submit a different
organization. Older builds only prefill the form.

The DA session does not determine which entitled Adobe organization to use.
The first organization selection is still required. If storage is blocked or
full, manual entry remains available. Automatic connection never creates,
publishes, activates, or stops an experiment.

Main and feature branches have separate origins. Users enter the organization
once per origin/browser. Clearing browser site data removes the saved value.

**Never share the MFE iframe URL, token, raw authentication context, or request
authorization headers.** Its fragment can contain credentials. After the MFE
loads, unrestricted accessibility snapshots can expose that URL; use rendered
screenshots and narrowly scoped checks instead.

## 8. Validate the integration

Verify these independently:

| Check | Evidence |
|---|---|
| Runtime | The preview uses the genuine installed engine and exposes its version/configuration. |
| Preview transport | The panel receives a reply from the correct page/session, including on an uninstrumented page. |
| Authentication | The production MFE renders for the entitled organization and backend requests succeed. |
| Remembered connection | On updated builds, reload and reopen the panel: the MFE appears without another organization entry or connection click; tokens are not stored. Older builds only prefill. |
| Organization switching | **Change Adobe organization** returns to the form and allows manual reconnection. |
| Navigation/highlighting | Supported requests affect only the current site/page and clear their temporary outlines. |

For a safe runtime check, select the **WYSIWYG preview frame** in browser
developer tools, not the DA top window:

```js
const runtime = window.aem || window.hlx;
({
  version: runtime?.experimentation?.version,
  experiments: (runtime?.experiments || []).map(({ config }) => ({
    id: config.id,
    status: config.status,
    running: Boolean(config.run),
  })),
});
```

This does not inspect tokens or the MFE iframe URL.

### Authorized experiment lifecycle

Use a dedicated page, recognizable control/challenger content, and a bounded
date range. Preserve consent requirements; do not disable consent or change RUM
sampling implicitly to make a test pass.

Start with an inactive draft. Validate saved configuration, actual variant
delivery, a working CTA, and published deactivation using the site's supported
authoring and delivery workflow. Obtain authorization before content creation,
publishing, activation, stopping, or deletion. Leave the test stopped and report
any pages left published.

A forced URL such as `?experiment={experiment-id}/challenger-1` can deliberately
run an inactive experiment. Verify stopped behavior on a fresh **unforced** URL.
Refresh cached challenger responses when validating newly published changes.

An API-driven runtime lifecycle is not proof that the MFE's complete
Save/Activate/Stop UI workflow succeeds. A configured 50/50 split is not a
statistical allocation test, and CTA navigation is not proof of analytics
ingestion/reporting.

## 9. Troubleshooting

| Symptom | Check or next action |
|---|---|
| Panel absent from tool selector | Verify the saved `library` row, deployed entry point, and reopened workspace. |
| Preview does not respond | Use Layout/Split view; confirm the same branch/origin, loaded engine/bridge, and available sessionStorage. |
| Authentication or backend denied | Confirm DA sign-in, organization entitlement, and actual backend status. Never fabricate successful data. |
| Organization not prefilled | Check the origin/browser and localStorage availability; submit it once on the new origin. |
| Connection form still appears after DA login | First use still requires an entitled organization. Confirm the automatic-opening update is deployed, the saved organization is valid, and the preview has initialized; check any connection error before retrying. |
| `/config.json`, languages, nav, or footer missing | Resolve the site's real storefront/content prerequisites separately. They are not UI adapter fixes. |
| Palette stylesheet/import-map errors | Diagnose the editor integration separately; do not bundle unrelated changes into the contextual UI. |
| ProseMirror `TextSelection` warning | Trace upstream DA editor behavior; do not patch minified vendor code or `scripts/aem.js` to suppress it. |
| MFE asks for removed `v2/package.json` | Report the production-MFE dependency issue; do not downgrade the site's runtime branch. |
| New branch has missing baseline scripts/styles | Check Code Sync and deployed source. An authorized administrator can request a full Code Bus resync and verify zero failed files. |

A Code Bus resync is a code deployment repair, not content publication.
Use supported authenticated admin tooling and keep tokens out of shell commands.
Do not hide HTTP failures with mock configuration or fake empty responses.

### This repository's demo configuration

This fork intentionally runs a non-commerce, English-only demo.
It has a static English language sheet and skips commerce bootstrap.
Those choices are **not requirements** for contextual experimentation and must
not overwrite another site's working setup.

Real navigation and footer fragments still need to be authored/previewed where
required. Installation of the panel does not generate them. If language
management moves into DA, remove the static JSON only after its authored
replacement is ready so it cannot shadow the sheet.

## Supported scope and remaining limitations

The adapter supports genuine configuration, validated same-site navigation,
and highlight/clear requests. Selector editing, temporary DOM previews, and
unsupported native save actions are not implemented. Save changes before
navigating to another variant.

Runtime delivery has been exercised in this environment, but a complete
authenticated MFE Save/Activate/Stop UI run and analytics ingestion/reporting
remain separate validation requirements. Do not present unit tests, source
comparisons, or a PageSpeed result as proof of those capabilities.

For deployment, use a feature branch, include real AEM/DA test URLs in the PR,
check lint/performance automation, and require human review before merging.
After merge, verify main serves the tested code and use the normal main workspace
URL without the feature `ref`.

## References

- [AEM developer tutorial](https://www.aem.live/developer/tutorial)
- [Adobe experimentation runtime](https://github.com/adobe/aem-experimentation)
- [DA Experience Workspace documentation](https://www.aem.live/docs/ew/about)
- [Repository README](https://github.com/sudo-buddy/frescopa26/blob/main/README.md)
- [Reusable DA contextual experimentation skill](https://github.com/sudo-buddy/frescopa26/blob/main/.github/skills/da-contextual-experimentation/SKILL.md)
- [UI-only upstream proposal: markszulc/frescopa26#47](https://github.com/markszulc/frescopa26/pull/47)
