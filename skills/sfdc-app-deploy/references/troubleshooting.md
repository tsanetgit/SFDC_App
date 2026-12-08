# Troubleshooting

Start with the error log. Each entry below is keyed on the exact **Context** value the
package writes, then gives what the admin sees, what it means, and what to do.

## Read the error log

Run in the Developer Console Query Editor (Setup, Developer Console, Query Editor tab) or
in Workbench:

```sql
SELECT CreatedDate, CreatedBy.Name, tsanetconnect__Context__c, tsanetconnect__Type__c,
       tsanetconnect__ErrorMessage__c, tsanetconnect__StackTrace__c,
       tsanetconnect__Case__c, tsanetconnect__TSANetCase__c
FROM tsanetconnect__TSANetError__c
ORDER BY CreatedDate DESC
LIMIT 200
```

To look at one kind, add `WHERE tsanetconnect__Context__c = '<CONTEXT>'` before
`ORDER BY`. The message field is long text and can't be filtered on.

How to read it:

- **Created By** tells you which path failed. The integration user means the scheduled
  sync or a webhook delivery. An agent means something that agent did in the UI. An
  automation user (a flow or integration of the org's own) means an action it took. After
  an agent or automation acts on a TSANet case, the package refreshes that case as the
  same user, so its errors carry that user too. A "Site Guest User" means an old 2.13
  webhook.
- **Group by Context and look at the newest row of each.** Many rows from install day
  that have stopped are history; the contexts still appearing today are the work.
- Exports can be in the admin's local time zone. Say which when comparing times with
  TSANet.

## Diagnostics (read-only)

Run these in the same Query Editor. They change nothing. Replace `<integration user>`
with the integration user's full name.

**What is failing, and since when** (last 7 days; change the range as needed):

```sql
SELECT tsanetconnect__Context__c, tsanetconnect__Type__c, CreatedById,
       COUNT(Id) rowCount, MIN(CreatedDate) firstSeen, MAX(CreatedDate) lastSeen
FROM tsanetconnect__TSANetError__c
WHERE CreatedDate = LAST_N_DAYS:7
GROUP BY tsanetconnect__Context__c, tsanetconnect__Type__c, CreatedById
ORDER BY MAX(CreatedDate) DESC
```

The query returns user Ids. To see who they are, run
`SELECT Id, Name FROM User WHERE Id IN ('<id>', '<id>')` with the Ids it returned.

**The integration user's license and profile:**

```sql
SELECT Name, Username, IsActive, Profile.Name, Profile.UserLicense.Name
FROM User WHERE Name = '<integration user>'
```

Expect `IsActive` true and a license of `Salesforce`.

**Its TSANet permission sets, and whether it can create Cases** (two queries; run each
on its own):

```sql
SELECT PermissionSet.Label FROM PermissionSetAssignment
WHERE Assignee.Name = '<integration user>' AND PermissionSet.NamespacePrefix = 'tsanetconnect'

SELECT Parent.Label, Parent.IsOwnedByProfile, PermissionsRead, PermissionsCreate
FROM ObjectPermissions
WHERE SobjectType = 'Case' AND ParentId IN
      (SELECT PermissionSetId FROM PermissionSetAssignment WHERE Assignee.Name = '<integration user>')
```

Expect `TSANet Integration User Access` in the first, and `PermissionsCreate` true on
at least one row of the second (usually the profile's).

**Whether it has Chatter** (Case feed posts are Chatter posts):

```sql
SELECT Label, IsOwnedByProfile, PermissionsChatterInternalUser
FROM PermissionSet
WHERE Id IN (SELECT PermissionSetId FROM PermissionSetAssignment WHERE Assignee.Name = '<integration user>')
```

Expect `PermissionsChatterInternalUser` true on at least one row.

**Whether it can see a given Case** (use a Case whose feed post failed, and the
integration user's Id):

```sql
SELECT RecordId, HasReadAccess, HasEditAccess
FROM UserRecordAccess
WHERE UserId = '<integration user Id>' AND RecordId = '<Case Id>'
```

Expect `HasReadAccess` true. False usually means Case sharing is Private and no sharing
rule includes the integration user.

**The credential records:**

```sql
SELECT Name, tsanetconnect__isPrimary__c, tsanetconnect__isConnected__c,
       tsanetconnect__NamedCredential__c, tsanetconnect__CompanyName__c, CreatedBy.Name
FROM tsanetconnect__TSANet_Credentials__c
```

Expect exactly one primary record, connected, created by the integration user.

**The sync jobs:**

```sql
SELECT CronJobDetail.Name, State, NextFireTime, CreatedBy.Name
FROM CronTrigger WHERE CronJobDetail.Name LIKE 'TSANetScheduledJob%'
```

Expect four jobs named after the primary record's Id, created by the integration user.

## Errors by Context

### `TSANET_NOTE_FEED_ITEM_ERROR`: "No access to entity"

**Seen:** Type `System.NoAccessException`, created by the integration user, repeating
whenever a partner adds a note.

**Means:** the note itself synced (it is in TSANet Notes), but the package could not
post it to the linked Salesforce Case's feed, because Salesforce refused the integration
user access to Case feed posts.

**Do:** check these on the integration user, using the diagnostics above before and
after each change:

1. **License:** a full **Salesforce** license. A **Salesforce Integration** license
   doesn't include Chatter.
2. **Chatter:** if its profile or license has Chatter off, turn on **Chatter Internal
   User**.
3. **Case permissions:** Read and Create on Case, on its profile or in a permission set.
   The package checks Case create before posting, and `TSANet Integration User Access`
   grants Case read only. If the org's own automation updates Case fields during the
   sync, it also needs Edit and access to those fields.
4. **Case record access:** with Private Case sharing, it may not see the Cases it posts
   to. Share them with it, for example with a sharing rule to a public group that
   contains it.
5. Keep `TSANet Integration User Access` assigned.

Do 2 and 3 together: with Chatter but without Case create, the error stops, but notes
still never reach the feed and nothing is logged. To confirm, have the partner add a
**new** note and check the Case feed for a post titled `TSANet Note - ` and the note's
token. The package posts only notes created that day, so notes that failed on earlier
days stay off the feed; they are still on the TSANet case.

**If it still fails:** this error has been seen to continue with all of the above in
place, in an org whose own automation accepted cases when an agent added a comment. Ask
for a debug log on the integration user covering the failing step (with the matching
error row's time), the diagnostics results, and the org's own flows, triggers or other
automation on Case, Case Comment or FeedItem with the user each runs as, and send them
to TSANet.

<!-- PROVISIONAL(tsanetgit/SFDC_App#243): the Case Create requirement and the feed-item defect note follow the 2.14.0 guard; when #243 closes, keep or drop Case Create to match the fix, and update evals/evals.json to match. -->
**Known 2.14.0 defect:** when the user can't create feed posts, the package should skip
quietly but instead logs this error, because it strips inaccessible fields before its
own permission check (`tsanetgit/SFDC_App#243`). That permission set's description also
says it suits the Salesforce Integration license, which is wrong for webhooks; follow
the license rule above.

### `TSANET_NOTE_FEED_ITEM_MAPPING_ERROR`: "Error while parsing Rich Text Content"

**Seen:** "Error while parsing Rich Text Content: The markup in the document following
the root element must be well-formed." Created By is whoever's transaction saved the
note: the integration user for a sync or webhook, or the user who acted, for the refresh
after an action. Other notes on the same case post normally.

**Means:** the note synced and the permission checks passed, but Salesforce rejected the
Case feed post's body. Before posting, the package cleans up the note's HTML for the
feed. When the HTML has a `<div>` with attributes, such as a styled email footer,
signature or quoted reply, the cleanup removes the opening tag but turns the closing
tag into `</p>`, which leaves an unmatched tag.

**Do:** nothing in the org fixes this; don't change permissions for it. The note is still
on the TSANet case; only its feed post is missing. Tell the admin that notes built from
styled HTML, often forwarded or copied emails, will fail the same way until the fix
ships, and that plain-text notes are not affected.

<!-- PROVISIONAL(tsanetgit/SFDC_App#249): describes the 2.14.0 sanitizer; when #249 closes, rewrite this entry to match the fix. -->
**Known 2.14.0 defect:** `tsanetgit/SFDC_App#249`.

### `TSANET_WEBHOOK_QUEUEABLE`: "TSANet Connect is not configured..."

**Seen:** Type `WebhookProcessingError`, message "TSANet Connect is not configured. Open
the primary TSANet Credentials record, select a Named Credential, and make sure its
External Credential principal has the client ID and secret."

- **Created by a Site Guest User:** an old 2.13 webhook is still registered and TSANet is
  still delivering to the Salesforce Site. The setup is not broken; the old subscription
  has to go. Follow `upgrade-from-2-13.md`, "Remove the old 2.13 webhook".
- **Created by the integration user:** the primary credential really isn't usable. Check
  that the primary TSANet Credentials record has a Named Credential selected and that the
  `TSANetApp` principal shows Authentication Status `Configured` (install Step 2.1).

### "You don't have read permissions on the User External Credential object."

**Seen:** Type `System.CalloutException`, under the context of whatever made the call:
usually `TSANET_QUEUEABLE_JOB_ERROR` (the scheduled sync) or `TSANET_WEBHOOK_QUEUEABLE`
(webhook processing), created by the integration user. Under `TSANET_WEBHOOK_DELETE` it
was the admin who deleted a webhook record (see that entry).

**Means:** the user who made the call has no read access on User External Credential.
For the integration user, the `TSANet Integration User Access` permission set grants it.

**Do:** assign that set to the integration user (install Step 1). The errors stop on
the next sync.

### `SEARCH_TSANET_COMPANIES`: "We couldn't access the credential(s)..."

**Seen:** created by an agent: "We couldn't access the credential(s). You might not have
the required permissions, or the external credential "<name>" might not exist." The agent
sees an error when searching for a partner company.

**Means:** that user has no access to the External Credential.

**Do:** assign `TSANet Connect Permissions (Employee)` (or Admin) to the agent. If it
still fails with the set assigned, check whether the agent's profile has read access on
User External Credential, and send TSANet the profile name with the error row.

### `CREATE_TSANET_COLLABORATION_REQUEST`: "Invalid email address..."

**Seen:** created by an agent: "Invalid email address: user@example.com.invalid. Reason:
Email must be from the company domain: example.com".

**Means:** TSANet accepts only emails on the member company's registered domains. A
`.invalid` suffix comes from a sandbox refresh, which appends it to every user's email.

**Do:** in a sandbox, correct the emails of users who own or submit TSANet cases (Setup,
Users). In production, the user needs an email on a registered domain; if the company
uses another real domain, ask TSANet to add it to the company.

### `UPSERT_ERROR_LOG`: "TSANet: New Collaboration Case Notification" process failed

**Seen:** Type `Database.Error.INVALID_FIELD`, message beginning "Upsert FAILED on
tsanetconnect__TSANetCase__c" and containing "CANNOT_EXECUTE_FLOW_TRIGGER: recipientIds
must be active to receive a notification". Often on the first sync, for older cases.

**Means:** the package's `TSANet: New Collaboration Case Notification` flow runs whenever
a TSANet case record is created. It sends a Salesforce notification through `TSANet:
Send Notification (Subflow)`: to the linked Case's owner when that is an active user
(skipped when the owner is inactive), and otherwise, when there is no linked Case or the
Case is owned by a queue, to the user running the sync, the one in the row's Created By.
Salesforce refused that recipient, and the failure stopped the TSANet case from saving
on that run.

**Do:** check that the user in Created By (normally the integration user) is active and
holds a full Salesforce license, as install Step 1 requires. If the same cases keep
failing on later syncs, send TSANet the rows.

<!-- PROVISIONAL(tsanetgit/SFDC_App#244): describes the 2.14.0 notification flow; when #244 closes, rewrite this entry and its eval assertion to match the fix. -->
**Known 2.14.0 defect:** a failed notification should not block the save
(`tsanetgit/SFDC_App#244`).

### `UPSERT_ERROR_LOG`: "fields being inaccessible", after an agent or automation action

**Seen:** Type `Database.Error.CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY`, message beginning
"Upsert FAILED on tsanetconnect__TSANetCase__c" or "tsanetconnect__TSANetNote__c" and
containing "Operation failed due to fields being inaccessible", created by an agent or
automation user, not the integration user. The rows come in a group a few seconds after
the action: one for the TSANet case and one for each of its notes. In 2.14.0 the fields
named are usually the five added in 2.14: `DocumentId__c` and `DocumentName__c` on
TSANet Case, `Type__c`, `Direction__c` and `CompanyId__c` on TSANet Note.

**Means:** the action reached TSANet. The refresh after it failed, so the TSANet case
record may not show the new status and new notes may be missing. That refresh runs after
accept, reject, close, request or send information, a new note, a new collaboration
request, and a change of owner or response, as the user who acted, in user mode. In 2.14
the TSANet Case and Note field access moved into `TSANet Integration User Access`; the
Employee and Admin permission sets no longer grant it.

**Do:** for an automation user, assign `TSANet Integration User Access` or run the
automation as the integration user. For an agent or admin, grant Read and Edit on the
fields in `Fields=[...]` on the profile or a permission set of the org's own. To check a
user's access to those fields:

```sql
SELECT Field, PermissionsRead, PermissionsEdit, Parent.Name
FROM FieldPermissions
WHERE ParentId IN (SELECT PermissionSetId FROM PermissionSetAssignment WHERE AssigneeId = '<user Id>')
AND Field IN ('tsanetconnect__TSANetCase__c.tsanetconnect__DocumentId__c',
              'tsanetconnect__TSANetCase__c.tsanetconnect__DocumentName__c',
              'tsanetconnect__TSANetNote__c.tsanetconnect__Type__c',
              'tsanetconnect__TSANetNote__c.tsanetconnect__Direction__c',
              'tsanetconnect__TSANetNote__c.tsanetconnect__CompanyId__c')
```

A field missing from the results, or with `PermissionsEdit` false everywhere, is one the
user can't write. To confirm, repeat the action on a test case: no new rows, and the
status and notes update.

<!-- PROVISIONAL(tsanetgit/SFDC_App#248): describes 2.14.0 behavior; when #248 closes, rewrite this entry to match the fix. -->
**Known 2.14.0 defect:** a regression from 2.13, where the Employee and Admin permission
sets granted this field access (`tsanetgit/SFDC_App#248`). The fix above still applies.

### `UPSERT_ERROR_LOG`: any other message

**Seen:** "Upsert FAILED on <object> [row#n] | externalId(...)=... | StatusCode=... |
Fields=[...] | Message=...", followed by the failing record.

**Do:** read StatusCode and Message. A validation rule, required field, duplicate rule or
flow of the org's own that blocks TSANet records shows up here. Fix or exempt it for the
integration user. Remove customer data before sending a row to TSANet.

### `TSANET_QUEUEABLE_JOB_ERROR`: "Unexpected character ('<' ..."

**Seen:** Type `System.JSONException`, ending "| page=<n>".

**Means:** TSANet (or something in front of it) returned an HTML page instead of JSON,
for example during maintenance. The next sync retries.

**Do:** nothing if it happened once. If it repeats, send TSANet the times (with the time
zone) and page numbers.

### `TSANET_QUEUEABLE_JOB_ERROR` with "Unauthorized" or an OAuth token message

**Means:** TSANet rejected the client credentials. The package then unchecks **Is
Connected** on the primary record and stops its scheduled jobs, so syncing stops until
someone fixes it.

**Do:** confirm with TSANet that the client ID and secret are current. Re-enter them on
the `TSANetApp` principal (install Step 2.1). Then, as the integration user, uncheck and
re-check **Is Primary** on the credential record, saving each time. That reconnects it
and schedules the jobs again.

### `TSANET_ACCOUNT_SYNC`

**Means:** the first sync after a credential record became primary failed. **Is
Connected** stays unchecked and no jobs are scheduled. The message says why:
"TSANet Connect is not configured..." means no Named Credential is selected on the
record; a callout message means the client ID and secret, or the integration user's
permission sets.

**Do:** fix the cause, then uncheck and re-check **Is Primary** as the integration user.

### `TSANET_WEBHOOK_REGISTER`

**Means:** saving a new TSANet Webhook failed. The form showed the same message.

**Do:** check the External Client App: Client Credentials flow enabled, Run As set to the
integration user, and the Consumer Key and Secret copied into Client Id and Client
Secret exactly (install 3.2 to 3.4). The Callback URL must be the My Domain URL with
`/services/apexrest/tsanetconnect/webhook`.

### `TSANET_WEBHOOK_DELETE`

**Means:** a webhook record was deleted, but the call asking TSANet to remove its
subscription failed. The delete call runs as the user who deleted the record, so "You
don't have read permissions on the User External Credential object" means that user
couldn't call TSANet. The Salesforce record is gone either way.

**Do:** send TSANet the Webhook Id from the row and ask them to remove that
subscription. See `upgrade-from-2-13.md`.

## Symptoms with no error row

**Partner requests or notes never arrive, and nothing is logged.** Webhook deliveries
that fail authentication never reach Salesforce, so nothing is logged in the org.
Check the webhook record (**Active**, both Event Types), the External Client App (Client
Credentials flow, Run As), and that the integration user is active. The scheduled sync
still brings records in within 15 minutes, so data arriving late but not immediately
points at the webhook. Ask TSANet for the delivery status of the Webhook Id.

**Is Connected is unchecked.** See `TSANET_ACCOUNT_SYNC` and the "Unauthorized" entry.

**No `TSANetScheduledJob` jobs in Setup, Scheduled Jobs.** The credential never
connected, or an authentication failure stopped them. Fix the cause, then uncheck and
re-check **Is Primary** as the integration user.

**Debug logs.** For anything else, add a trace flag on the integration user (Setup,
Debug Logs, User, the integration user, debug level `SFDC_DevConsole`), reproduce, and
read the log for permission errors, Apex exceptions and flow failures.

## Sources, for anyone checking

Each Context is logged in `force-app/main/default/` at 2.14 (classes under `classes/`):
`TSANET_NOTE_FEED_ITEM_ERROR` at `TSANetNoteTriggerHelper.cls:53`;
`TSANET_NOTE_FEED_ITEM_MAPPING_ERROR` at `TSANetNoteTriggerHelper.cls:136`, `:153`;
`TSANET_WEBHOOK_QUEUEABLE` at `TSANetWebhookQueueable.cls:4`, `:52`, `:159`;
`SEARCH_TSANET_COMPANIES` in `lwc/companySelector/companySelector.js:80`, `:124`;
`CREATE_TSANET_COLLABORATION_REQUEST` in `lwc/tsaNetCaseCreator/tsaNetCaseCreator.js:77`,
`:83` and `lwc/tsaNetCaseCreatorFlow/tsaNetCaseCreatorFlow.js:36`, `:84`;
`UPSERT_ERROR_LOG` at `ErrorManager.cls:69-78`; `TSANET_QUEUEABLE_JOB_ERROR` at
`TSANetQueueableJob.cls:104-107`; `TSANET_ACCOUNT_SYNC` at
`InternalProcessManager.cls:22-28`, `:44-46`; `TSANET_WEBHOOK_REGISTER` and
`TSANET_WEBHOOK_DELETE` at `TSANetWebhookService.cls:124`, `:209-229`. Also:

- not-configured message: `TSANetConstants.cls:109-111`; notes posted only on their day:
  `TSANetNoteTriggerHelper.cls:77`, `:83-86`; Case create: `TSANetHelper.cls:102-103`.
- notification recipient: `flows/TSANet_New_Case_Notification.flow-meta.xml:40-50` calls
  `flows/TSANetNotification.flow-meta.xml` (`:63-67`, `:89`, `:94`).
- feed HTML cleanup: `TSANetNoteTriggerHelper.cls:181`, `:198`, `:308-321`.
- refresh as the acting user: `TSANetAPIService.cls:34`, `:162`, `:180-185`, `:352-354` call
  `TSANetCaseRefreshService.cls:19-22`, `:34`; user-mode upsert at `TSANetService.cls:240-242`.
- "Unauthorized" disconnect: `TSANetQueueableJob.cls:108-110`, `:129-146`,
  `InternalProcessManager.cls:65-69`.

The `.invalid` suffix, the User External Credential message and debug logs are Salesforce
behavior, and the email-domain rule is TSANet's.
