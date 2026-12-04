# Fresh install and configuration (2.14)

Follows the GitBook Package Configuration page step for step; the section numbers below
are that page's. Do the steps in this order. Each one has a check, so the admin knows it
worked before moving on.

## Before you start

- **Which TSANet environment.** Production (`https://connect2.tsanet.org`) or Beta
  (`https://connect2.tsanet.net`). A sandbox normally connects to Beta. TSANet supplies a
  **client ID and client secret** for the environment; Beta access comes from
  `membership@tsanet.org`.
- **Who is the integration user.** One dedicated, active user. It must hold a full
  **Salesforce** user license, not a **Salesforce Integration** license.
- **In a sandbox:** fix the `.invalid` suffix on the emails of users who will own or
  submit TSANet cases (Setup, Users). TSANet rejects emails outside the company's
  registered domains.
- **Admin access** to Setup, and the ability to log in as another user (Setup, Login
  Access Policies, "Administrators Can Log in as Any User").

## Install the package

1. Open `https://github.com/tsanetgit/SFDC_App/releases`, copy the install link from the
   latest release, and open it in the browser while logged in to the target org.
2. Choose who to install for (all users, or specific profiles) and continue.

Check: Setup, Installed Packages lists the TSANet package with the release's version.

## Step 1: integration user and permission sets

1. Confirm the integration user's **User License** column reads `Salesforce`.
2. Assign permission sets (Setup, Permission Sets, open the set, Manage Assignments, Add
   Assignment):

   | Permission set | Assign to |
   |---|---|
   | `TSANet Connect Permissions (Admin)` | admins who set up and manage the package |
   | `TSANet Connect Permissions (Employee)` | every agent who works TSANet cases |
   | `TSANet Integration User Access` | the integration user only |

Assign `TSANet Integration User Access` now, although the guide covers it again in
3.1: the credential record in 2.3 starts the sync jobs as the integration user, and they
call TSANet through the External Credential, which needs this set's read access on User
External Credential. Without it, the first syncs log "You don't have read permissions on
the User External Credential object."

<!-- PROVISIONAL(tsanetgit/SFDC_App#243): the Case Create requirement and the feed-item defect note follow the 2.14.0 guard; when #243 closes, keep or drop Case Create to match the fix, and update evals/evals.json to match. -->
The integration user's profile must also allow **Create** on Cases. Before posting a
partner's note to the Case feed, the package checks that the running user can create
Cases, and `TSANet Integration User Access` grants Case read only. Without it, notes
still sync but never reach the Case feed.

Check: the integration user's Permission Set Assignments list shows the set, its
license is `Salesforce`, and its profile has Create on Cases (the diagnostics queries in
`troubleshooting.md` show all three).

## Step 2: TSANet credentials

**2.1, as your own admin user: enter the client ID and secret.**

1. Setup, Named Credentials. Open `TSANetAPI` (Production) or `TSANetAPIBeta` (Beta).
2. Open the External Credential it uses (`TSANetExternalCredential Prod` or
   `TSANetExternalCredential Beta`). Its OAuth settings ship preconfigured; don't change
   them.
3. Under Principals, edit **`TSANetApp`**, enter the client ID and secret from TSANet,
   and save.

Check: the principal's **Authentication Status** reads `Configured`. Do not continue
until it does: saving the primary record in 2.3 starts a callout to TSANet.

**2.2: log in as the integration user** (Setup, Users, Login next to the user) and stay
in that session for 2.3 and 2.4. The record created next is owned by this user, and the
package's scheduled jobs run as this user.

**2.3: create the TSANet Credentials record.** App Launcher, TSANet Credentials, New.
Named Credential: `TSANetAPI (tsanetconnect__TSANetAPI)` or
`TSANetAPIBeta (tsanetconnect__TSANetAPIBeta)`. Integration User: the integration user.
Save.

**2.4: confirm.** Refresh the page (the package sets the flags after its first callout).

Check: **Is Primary** and **Is Connected** are both checked, and **Company ID** and
**Company Name** show the member's TSANet company. Only one credential record may be
primary. Also check Setup, Scheduled Jobs: four jobs named
`TSANetScheduledJob - <credential record Id> - 00`, `- 15`, `- 30` and `- 45`, submitted
by the integration user. They run the 15-minute sync.

If **Is Connected** stays unchecked, the first sync failed and the jobs were not
scheduled: run the error-log query in `troubleshooting.md` and look for
`TSANET_ACCOUNT_SYNC`. After fixing the cause, retry the sync as the integration user by
unchecking **Is Primary**, saving, checking it again and saving: making a record primary
starts the sync again.

Log out of the integration user's session before Step 3.

## Step 3: webhooks

TSANet delivers new collaboration requests and notes to the org's Apex REST endpoint,
authenticating with OAuth client credentials through an External Client App. Every
delivery runs as the integration user. No Salesforce Site and no guest user are involved.

**3.1** Confirm `TSANet Integration User Access` is assigned to the integration user
(done in Step 1).

**3.2 Create the External Client App.** Setup, External Client App Manager, New External
Client App. Distribution State `Local`. Enable OAuth with scope
`Manage user data via APIs (api)` and enable **only** the Client Credentials flow. The
Callback URL is required by the form but never used; any HTTPS URL in the org works.
After creating it, on the Policies tab, edit OAuth Policies: Enable Client Credentials
Flow checked, **Run As** the integration user. Save.

**3.3** On the app's Settings tab, OAuth Settings, Consumer Key and Secret: the admin
keeps these for 3.4. They are entered once on the webhook form and sent to TSANet; they
are not stored in Salesforce.

**3.4 Create the TSANet Webhook.** App Launcher, TSANet Credentials, open the record,
TSANet Webhooks related list, New.

| Field | Value |
|---|---|
| Callback URL | filled in with `<My Domain URL>/services/apexrest/tsanetconnect/webhook`. Keep that path, and use the My Domain URL, never a Salesforce Site URL |
| Event Types | `collaboration-request.created` and `note.created` (both selected by default) |
| TSANet Credential | the record from 2.3 |
| Client Id / Client Secret | the Consumer Key / Consumer Secret from 3.3 |

**3.5 Confirm.** Check: the TSANet Webhooks related list shows the new record with
**Active** checked, a **Webhook Id**, and Event Types stored as
`org.tsanet.connect.collaboration-request.created;org.tsanet.connect.collaboration-request.note.created`.
Exactly one Active webhook should point at this org. Any other record whose Callback URL
is a Site domain is an old 2.13 webhook: see `upgrade-from-2-13.md`.

## End-to-end check

1. **Outbound:** an agent with the Employee set opens a Case, starts a new collaboration
   request and searches for a partner company. Results mean the credential works for
   that user.
2. **Inbound:** ask the TSANet contact or a test partner to send a test collaboration
   request (on Beta) to the member company. It should appear on the TSANet Cases tab
   within seconds through the webhook, or within 15 minutes through the scheduled sync.
   Notes on a TSANet case linked to a Salesforce Case also appear as posts on that
   Case's feed.
3. **Error log:** run the query in `troubleshooting.md`. A clean install shows no new
   rows.

## Optional, after it works

Lightning page layout, dynamic actions, the sync schedule (Salesforce cron has no `*/15`
form; one schedule per minute value) and the TSANet flows are covered under "Optional
configuration and reference" on the Package Configuration page.

## Sources, for anyone checking

Steps and order are the Package Configuration page's. Package facts are from
`force-app/main/default/` at 2.14 (classes under `classes/`):

- Case Create: `TSANetHelper.cls:102-103`. Integration User Access grants Case read only,
  and User External Credential read
  (`permissionsets/TSANet_Integration_User_Access.permissionset-meta.xml:571-577`, `:661-667`).
- `TSANetApp` and the `Prod` and `Beta` labels: `:24` and `:28` of
  `externalCredentials/TSANetExternalCredentialProd` and `...Beta.externalCredential-meta.xml`.
- The credential record: Is Primary defaults to checked
  (`objects/TSANet_Credentials__c/fields/isPrimary__c.field-meta.xml:4`); one primary
  (`TSANetCredentialsHelper.cls:40-47`); becoming primary starts the sync (`:19`), and
  unchecking aborts the jobs (`:63-68`); the sync, its failure and the jobs
  (`InternalProcessManager.cls:22-46`, `:115-119`).
- Webhooks: the endpoint (`TSANetWebhookRestService.cls:8`); event types
  (`lwc/tsaNetWebhookCreator/tsaNetWebhookCreator.js:64`, `TSANetWebhookService.cls:103`,
  `:180-192`); Client Id and Secret sent, never stored (`:66`, `:146-155`).
