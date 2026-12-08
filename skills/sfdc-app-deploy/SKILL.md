---
name: sfdc-app-deploy
description: >
  Help TSANet members (and anyone assisting them) install, configure, upgrade and
  troubleshoot the TSANet Connect Salesforce App, the tsanetconnect managed package
  built from tsanetgit/SFDC_App. Covers a fresh 2.14 install (integration user and
  license, permission sets, TSANet Credentials record, Named Credential, External Client
  App, TSANet Webhook), upgrading from 2.13 (removing the old Salesforce Site webhook
  and username/password setup), and reading the TSANet Error log
  (tsanetconnect__TSANetError__c) to explain each error and what to do. Use it whenever
  someone mentions the TSANet Salesforce App, the tsanetconnect package, TSANet
  Credentials, TSANet webhooks in Salesforce, TSANet errors in a Salesforce org, or
  collaboration requests or notes not showing up on a Salesforce Case, even if they
  never name the repository. For Connect REST API semantics (endpoints, case lifecycle
  rules) defer to the tsanet-connect skill; this skill owns getting the Salesforce App
  installed, configured and healthy.
---

# Installing and troubleshooting the TSANet Salesforce App

This skill helps a Salesforce admin at a TSANet member get the TSANet Connect Salesforce
App (managed package, namespace `tsanetconnect`) installed, configured and working, and
helps them read its error log when something goes wrong.

Facts below were checked against `main` of `tsanetgit/SFDC_App` and the GitBook
Package Configuration page on 2026-12-04, at release 2.14. If months have passed, check
the release version on the repository's Releases page and the current setup steps on the
GitBook page before relying on version-specific details.

## Sources, in order of authority

1. **GitBook, Salesforce App, Installation Guide, Package Configuration**
   (`https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration`).
   This page is current for 2.14 and is the authority for setup steps. If this skill and
   that page disagree, the page wins: tell the admin, and tell TSANet so the skill gets
   fixed. This skill adds to it in two places on purpose. It assigns `TSANet Integration
   User Access` in Step 1, which the page's Step 1 table lists but assigns only in 3.1,
   because the sync jobs start as the integration user in Step 2. And it requires Case
   Create on the integration user's profile, which the package checks before posting a
   note to the Case feed and the page doesn't mention. The page's full-license
   rule for the integration user stands, although that permission set's own description
   in Salesforce says it fits the Salesforce Integration license.
2. **The package itself** (this repository, `force-app/`). Error contexts, field names
   and job names in this skill come from the code.
3. **The Installation Guide page is partly 2.13 text.** It still says to check "grant
   access to these third-party websites" (2.14 ships no Remote Site Settings; callouts
   go through Named Credentials) and its upgrade link points at an old repository name.
   The Debug & Report Issues page was rewritten for 2.14 and links to the
   [SFDC_App wiki](https://github.com/tsanetgit/SFDC_App/wiki), the member-facing
   version of `references/troubleshooting.md`.

<!-- PROVISIONAL(tsanetgit/SFDC_App#243): the Case Create requirement and the feed-item defect note follow the 2.14.0 guard; when #243 closes, keep or drop Case Create to match the fix, and update evals/evals.json to match. -->

## What 2.14 needs, in one screen

- **An integration user with a full Salesforce license** and a profile that allows
  Create on Cases. A Salesforce Integration license is not enough: webhooks run as this
  user, and without both, partners' notes never reach the Case feed. If Case sharing is
  Private, it also needs access to the Cases it posts to, for example through a sharing
  rule.
<!-- PROVISIONAL(tsanetgit/SFDC_App#248): the automation-user requirement follows the 2.14.0 refresh; when #248 closes, keep or drop it to match the fix. -->
- **Permission sets:** `TSANet Integration User Access` on the integration user;
  `TSANet Connect Permissions (Admin)` for admins; `TSANet Connect Permissions (Employee)`
  for every agent who works TSANet cases. An automation user that accepts, rejects,
  closes or adds notes to TSANet cases also needs `TSANet Integration User Access`, or
  should run as the integration user.
- **The Named Credential the package ships** (`TSANetAPI` for Production, `TSANetAPIBeta`
  for Beta), with the client ID and secret TSANet supplied entered on its External
  Credential principal `TSANetApp`. No TSANet password is stored in Salesforce.
- **One TSANet Credentials record**, created while logged in as the integration user,
  with **Is Primary** and **Is Connected** checked.
- **An External Client App** with only the Client Credentials flow enabled and Run As set
  to the integration user, and **one TSANet Webhook** whose Callback URL is
  `<My Domain URL>/services/apexrest/tsanetconnect/webhook`. No Salesforce Site and no
  guest user.

## Choose the path

**"We're installing for the first time"** → `references/install-and-configure.md`.

**"We had 2.13 and upgraded" or "we see errors from a Site Guest User"** →
`references/upgrade-from-2-13.md`. The old Site webhook and old jobs have to go.

**"Something is failing" or "here is our TSANet error log"** →
`references/troubleshooting.md`. Run its error-log query first; every entry there is
keyed on the exact Context value the package writes.

## How to help

- **Ask for the error log early.** One query (in `references/troubleshooting.md`) shows
  what failed, when, and as which user. The user column alone often names the cause: a
  "Site Guest User" row means an old 2.13 webhook; an integration-user row with "No
  access to entity" means its license, Chatter, Case permissions or Case sharing; an
  agent or automation row with "fields being inaccessible" means that user's field
  access.
- **Work in the order the guide sets.** Most install failures are steps done out of
  order: the credential record created before the client ID and secret were saved, or
  created as an admin instead of the integration user.
- **Sandbox first.** A refreshed sandbox appends `.invalid` to every user's email, and
  TSANet rejects emails outside the member company's registered domains. Fix user emails
  in a sandbox before testing outbound requests.
- **Production vs Beta.** Production is `https://connect2.tsanet.org`, Beta is
  `https://connect2.tsanet.net`. Beta credentials come from TSANet
  (`membership@tsanet.org`). A sandbox normally connects to Beta.
- **Known 2.14.0 defects** are marked as such in `references/troubleshooting.md`. Say
  so plainly; don't present a package bug as the admin's misconfiguration.

## Credential hygiene

Never ask the admin to paste a client secret, consumer secret, password or token into
the conversation, and never write one into a file. They enter secrets directly in
Salesforce Setup; you only need to know whether a field is filled in. If someone pastes
a secret anyway, don't repeat it or use it, and tell them to rotate it:
- **The TSANet client secret** (Named Credential): ask TSANet for a new one and enter
  it on the `TSANetApp` principal.
- **The External Client App's consumer secret:** rotate it on the app, then delete the
  TSANet Webhook record and create a new one with the new values. The record doesn't
  store them: they reach TSANet only when the record is created, and deleting it removes
  TSANet's subscription. Delete it as an admin with `TSANet Connect Permissions (Admin)`
  who can search partner companies, then check the error log for
  `TSANET_WEBHOOK_DELETE`, as in `references/upgrade-from-2-13.md`. Partner updates
  still arrive through the 15-minute sync in between.

When the admin shares error rows or screenshots, use placeholders such as
`<My Domain URL>` and `user@example.com` in anything you write down. Real org IDs,
usernames and customer case content stay in their org and in their message to TSANet.

## Escalating to TSANet

When something here doesn't resolve it, the admin sends TSANet (their TSANet contact,
or `https://github.com/tsanetgit/SFDC_App/issues` for a package bug, with no customer
data in a public issue):

- the package version (Setup, Installed Packages);
- whether the org is Production or a sandbox, and which TSANet environment it connects to;
- the error-log rows (Created Date, Created By, Context, Type, Message), with customer
  details removed;
- for webhook problems, the TSANet Webhook record's **Webhook Id**, **Callback URL**
  domain and **Active** value.
