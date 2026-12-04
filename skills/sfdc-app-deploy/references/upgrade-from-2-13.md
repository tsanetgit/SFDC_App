# Upgrading from 2.13 to 2.14

2.14 changes how the package authenticates in both directions, so an upgrade is a new
setup plus removing the old one. Upgrading the package alone leaves the 2.13 pieces in
place, and the old webhook keeps firing.

| | 2.13 | 2.14 |
|---|---|---|
| Salesforce to TSANet | TSANet username and password on the TSANet Credentials record, Remote Site Settings | Named Credential with an OAuth client ID and secret from TSANet; no password in Salesforce |
| TSANet to Salesforce (webhooks) | a public Salesforce Site; deliveries run as the Site guest user | an External Client App; deliveries run as the integration user, at `<My Domain URL>/services/apexrest/tsanetconnect/webhook` |

## Order of work

1. **Upgrade the package** with the install link from the latest release on
   `https://github.com/tsanetgit/SFDC_App/releases`.
2. **Take the old record off primary.** As an admin, open the old 2.13 TSANet
   Credentials record, uncheck **Is Primary** and save. This stops its scheduled jobs,
   so nothing syncs until the new record connects in the next step.
3. **Set up 2.14 completely**, Steps 1 to 3 in `install-and-configure.md`: integration
   user with a full Salesforce license, permission sets, client ID and secret on the
   Named Credential, a **new** TSANet Credentials record created as the integration user
   (Is Primary is checked by default), the External Client App, and a new TSANet
   Webhook. The new record must show **Is Primary** and **Is Connected**.
4. **Remove the old webhook** (below). Do this after step 3: removing it calls TSANet
   through the new, connected credential.
5. **Remove the old credential record and its jobs** (below).
6. **Check** (below).

## Remove the old 2.13 webhook

The 2.13 webhook points at the Salesforce Site. Until TSANet's subscription is deleted,
TSANet keeps delivering to it, and every delivery logs a `TSANET_WEBHOOK_QUEUEABLE` error
as the Site guest user ("TSANet Connect is not configured..."), because the guest user
cannot read the credential record.

Deleting the old TSANet Credentials record does **not** remove it: the webhook records
survive with an empty TSANet Credential field, and TSANet's subscription stays active.
Delete the webhook record itself.

1. In the Developer Console Query Editor (or Workbench), list the webhook records:

   ```sql
   SELECT Id, Name, tsanetconnect__WebhookId__c, tsanetconnect__CallbackUrl__c,
          tsanetconnect__Active__c, tsanetconnect__TSANetCredential__c, CreatedDate
   FROM tsanetconnect__TSANetWebhook__c
   ORDER BY CreatedDate
   ```

2. Identify the old one. All three of these should agree before anything is deleted:
   - its **Callback URL** is a Salesforce Site domain (for example one ending in
     `.my.salesforce-sites.com` or `.force.com`, or a custom Site domain), while the 2.14
     record's Callback URL starts with exactly the URL shown in Setup, My Domain;
   - its **CreatedDate** is older than the 2.14 record's;
   - its **TSANet Credential** is empty or the old 2.13 record.

   Write down its **Webhook Id** and Callback URL. **Do not delete the 2.14 webhook**, the
   one at the My Domain URL; that stops inbound delivery.
3. Delete only the old record, as an admin with `TSANet Connect Permissions (Admin)` (the
   integration user's permission set can't delete webhook records). In the Query Editor,
   select the row and Delete Row.

When a webhook record that has a **Webhook Id** is deleted and its Callback URL ends in
`/services/apexrest/tsanetconnect/webhook`, the package asks TSANet, in the background
and as the user who deleted it, to delete the subscription with that Webhook Id (it uses
the v1 delete path, `/v1/webhooks/{id}`, which matches a 2.13 subscription). A Site
URL for the package's endpoint normally ends that way. That user must be able to call
TSANet: before deleting, check they can search for a partner company from a Case (the
same kind of call).

Source, for anyone checking: the suffix check is `isSalesforceWebhook` in
`force-app/main/default/classes/TSANetWebhookTriggerHandler.cls` (lines 43-46 at 2.14).
2.13 used the same suffix: `TSANetWebhookTriggerHandler.cls` lines 52-53 and
`TSANetCredentialsHelper.cls` line 108 at tag `Release-v2.13`. The delete path is
`webhook_by_id` in `EndpointManager.cls`.

Check: wait a minute, then run the error-log query in `troubleshooting.md`.

- A `TSANET_WEBHOOK_DELETE` row means the delete did not reach TSANet or TSANet refused
  it. Its message says why; "You don't have read permissions on the User External
  Credential object" means the deleting user couldn't call TSANet.
- If the record had no Webhook Id, or its Callback URL did not end in that path, the
  package deleted only the Salesforce record and made no call.

In either case, send TSANet the Webhook Id and the Callback URL domain and ask them to
remove that subscription. Do the same if guest-user rows keep appearing after the
delete, even with no `TSANET_WEBHOOK_DELETE` row, or if the record was deleted earlier
and you no longer have the Webhook Id: TSANet can find the subscription from the member
company.

Once the old webhook is gone, the Salesforce Site is no longer needed for TSANet. If
nothing else uses it, the admin can deactivate it and remove the TSANet access its guest
user profile was given.

## Remove the old credential record and its jobs

1. Make sure the old record is no longer primary (Order of work, step 2). A primary
   record can't be deleted
   ("You can’t remove primary credentials. Please mark them as non-primary and try
   again!").
2. Delete the old 2.13 TSANet Credentials record. Deleting a non-primary record also
   aborts the scheduled jobs named after it. In 2.13 that record held the TSANet API
   username and password, so deleting it also removes them from the org.
3. Check Setup, Scheduled Jobs. Every TSANet sync job is named
   `TSANetScheduledJob - <credential record Id> - 00` (and `15`, `30`, `45`). Only the
   four jobs with the new record's Id should remain. Delete any others.

## Other orgs still on 2.13

If TSANet reports that the member's API account is still logging in with a username and
password after the upgrade, some other org still runs 2.13: another sandbox, or a
production org not yet upgraded. Upgrade it the same way, or abort its TSANet scheduled
jobs if it is no longer used. Ask TSANet before they disable the old API password, so no
org still depends on it.

## Check

- The TSANet Webhooks related list on the new credential shows one Active webhook at the
  My Domain URL.
- No new `TSANET_WEBHOOK_QUEUEABLE` rows created by a Site guest user. A delivery from
  TSANet now creates a row only on failure, and then as the integration user.
- Setup, Scheduled Jobs shows exactly four `TSANetScheduledJob` jobs, all with the new
  credential record's Id, submitted by the integration user.
