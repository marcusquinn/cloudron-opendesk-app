# Changelog

All notable changes to this package are documented here. The Cloudron store
reads the `[X.Y.Z]` sections of [`CHANGELOG`](CHANGELOG); keep both in step.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.49] - 2027-01-02

### Changed

- Update opendesk to upstream commit 01e9e4b:
  - Send Resend mailboxes through Resend's API so replies keep their
    threading headers, allow importing a mailbox's older email as closed
    tickets, support multiple domains per company with automatic contact
    matching, and deduplicate group-forwarded mailbox copies.
  - Let the chat agent read pictures visitors send with vision-capable models
    (server-side OCR requires Tesseract, which is not bundled in this image),
    allow chat visitors to sign out and keep/merge chats after verifying a
    known address, open AI mail drafts for review when a check reason is
    supplied, and keep ticket row statuses clear of labels and waiting time in
    narrow lists.

## [0.2.48] - 2027-01-01

### Changed

- Update opendesk to upstream commit f26e5f3:
  - Give every ticket a state from new to finished with custom statuses,
    sidebar counts per status, and a status filter across the web app, API,
    automations, AI tools, and iPhone app.

## [0.2.47] - 2026-12-31

### Changed

- Update opendesk to upstream commit a816c71:
  - Add email code and magic-link sign-in on a redesigned sign-in page,
    one-prompt AI agent connection/sign-up with selectable mail accounts, and
    forwarding mail drafts with attachments (including AI-assisted draft
    sending with confirmation).
  - Show the articles, procedures and tools an AI answer used on the ticket
    timeline (including when a tool failed), and clear a ticket's notifications
    once it is closed, solved, answered or taken so badges reflect only items
    needing attention.

## [0.2.46] - 2026-12-30

### Changed

- Update opendesk to upstream commit 20e3353:
  - Support changing sign-in email via a verification link in the web app and
    admin panel, add Hebrew translation with right-to-left layouts, allow
    per-member ticket details ordering, and add custom HTTP ticket panel icons.
  - Improve Collab mail (background sending, inline recipient fixes, replying
    to or forwarding earlier messages, contact suggestions), notification
    controls (`NOTIFY_EMAIL_PER_TICKET`, message quoting, holding new-ticket
    alerts until mail sorting), Ollie handoff switches, chat widget "Talk to a
    person" toggle, and WCAG AA contrast updates.

## [0.2.45] - 2026-12-29

### Changed

- Update opendesk to upstream commit b6b41ce:
  - Update upstream Go dependencies (including `github.com/emersion/go-imap/v2`)
    and Elixir Mix dependencies in the realtime gateway.

## [0.2.44] - 2026-12-27

### Changed

- Update opendesk to upstream commit 8f83d77:
  - Verify ARC chains on forwarded inbound mail when the receiving server does
    not report an ARC or composite verdict, alongside Amazon SES inbound relay
    deployment support.

## [0.2.43] - 2026-12-25

### Changed

- Update opendesk to upstream commit 3aeb5d4:
  - Show shared mail on team pages, protect shared drafts and replies with live
    typing indicators, take Markdown notes from notes-only API keys, and copy a
    teammate's setup when inviting.
  - Open Collab replies in the pinned bar, clear unread counts when reading the
    last message, match loading rows to the inbox, paste links without site
    icons, and keep RTL list markers beside text in the web app and chat widget.

## [0.2.42] - 2026-12-24

### Changed

- Update opendesk to upstream commit b517cba:
  - Right-to-left layout for Hebrew and Arabic text across tickets, Collab, the
    editor and outgoing email, plus Hebrew in the help center and chat widget.
  - API keys with the new `members:write` scope can manage agents and viewers,
    and members can be added without an invitation on self-hosted instances.

## [0.2.41] - 2026-12-22

### Changed

- Update opendesk to upstream commit 7934df2.
- Upgrade final runtime stage to `cloudron/base:6.0.2` (SHA-pinned) while
  retaining the unsigned Redis APT source removal.
- Rebase `patches/0001-oidc-signup.patch` onto upstream `internal/core/oauth.go`
  and isolate `oidcSignup` into `internal/core/oidc_signup_cloudron.go` so
  future upstream `oauth.go` changes do not break routine bumps.

## [0.2.40] - 2026-12-14

### Changed

- Update opendesk to upstream commit 9c58935.

## [0.2.39] - 2026-12-13

### Changed

- Update opendesk to upstream commit af7068b.

## [0.2.38] - 2026-12-07

### Changed

- Update opendesk to upstream commit a1260a3: a member can ask at Send for an
  automatic follow-up when nobody replies, with their own follow-up texts.
  Includes database migration 000787, applied automatically on start.

## [0.2.37] - 2026-12-04

### Changed

- Update opendesk to upstream commit da63c8f: the chat widget can set ticket
  fields from the host page with `opendesk("ticket")` and tells the page when a
  visitor starts a chat. No database migrations.

## [0.2.36] - 2026-12-01

### Changed

- Update opendesk to upstream commit 200d822: Mail gets a page header and a
  centred list of two-line rows led by the sender's picture, the open email's
  actions are named, and replying is in one field. No database migrations.

## [0.2.35] - 2026-11-30

### Changed

- Upstream opendesk Cloud billing replaces the Collab plan with Premium, Pro
  with more AI and storage at $25 a seat; Collab comes with Pro, and the Collab
  access columns and the Collab plan price secrets are dropped. This package
  does not enable Stripe billing.
- Database migrations 000784 and 000785 run automatically on start.

## [0.2.34] - 2026-11-28

### Changed

- People can be imported from a CSV file with field mapping and duplicate
  handling, exported by selection or filter, and sent one message to many
  customers from the People list.
- WhatsApp messages become tickets through Meta's Cloud API, a chat visitor's
  address is verified with an emailed link, and a Voys call recording plays
  from its ticket.
- Reports narrow to one mailbox, one person or a team's members; signatures
  take pictures, address chips edit in place and ticket summaries follow the
  reader's language.
- Database migrations 000777 to 000783 run automatically on start.

## [0.2.33] - 2026-11-27

### Changed

- A new ticket can go to several people with Cc and Bcc from the dialog, reply
  drafts keep their recipients and sending address, and new ticket drafts
  survive reloads.
- A ticket, message or Mail conversation can be copied as a prompt for an AI
  agent, and attachment images, PDFs and text preview in a shared lightbox.
- Tickets are found by sender and recipient addresses in search and Ask AI;
  Reply all offers Cc to the other recipients of the customer's latest email.
- Forwarded mail counts as verified when compauth or a trusted ARC chain shows
  the original passed DMARC.
- Two small additive database migrations run automatically on start.

## [0.2.32] - 2026-11-25

### Changed

- A conversation stays unread while its AI draft is reviewed or discarded, and
  a discarded AI draft asks for feedback at once.
- Saved replies are available in the Mail composer, and searching from Unread
  finds read conversations too.
- Give feedback sits beside Comment while an AI draft is open, and a click on an
  AI draft strip opens the conversation.

## [0.2.31] - 2026-11-24

### Added

- MCP clients can sync contacts and companies by external id, log customer
  messages, attach files and reach supported API routes through a scoped bridge.

## [0.2.30] - 2026-11-23

### Fixed

- Reordering or recolouring inbox categories sorts again only the mail those
  changes can affect, so nothing else moves; Ollie prefers a category other
  than Primary.

### Added

- Collab keeps AI notes and shows visible AI skips.

### Changed

- Update opendesk from `a0544e8` to the immutable upstream commit
  `b3cefe99bc08f3be218573530d3a865daee2cd38` (issue #133).
- Database migrations 000773 and 000774 run automatically on start.
- All five Cloudron patches apply unchanged. Pinned Cloudron 6.0.1 base,
  verified STARTTLS, loopback-only realtime gateway, SSO, mailbox routing and
  help-center domain support are retained.

## [0.2.29] - 2026-11-21

### Added

- Search every settings section and field from the settings page and the
  command menu, and get answers to how-to questions from opendesk's settings
  and docs.
- Collab has a Mentions box that keeps conversations where a teammate mentions
  or answers you; teammates can reply to a specific comment, quoting it.
- Drag conversations onto a Collab category tab, reorder category tabs by
  dragging or by keyboard, and use up to 10 categories.
- The agent app is translated into Spanish.

### Fixed

- Sign-in works with OIDC providers that advertise their issuer with a
  trailing slash, such as authentik.
- Page shortcuts no longer act behind an open dialog, drawer or the command
  menu; a member who is not an admin sees only their own row in the Reports
  overview.
- Compose moves back from the Mail sidebar to the list header, and a sidebar
  section's title folds on every click.

### Changed

- Update opendesk from `76fa2b1` to the immutable upstream commit
  `a0544e81849e6db84f16924b63b0e7c6f4a18b01` (issues #124 and #129).
- The web build now includes the docs site's pages, from which upstream builds
  the settings and docs search index.
- Database migrations 000770 to 000772 run automatically on start.
- All five Cloudron patches apply unchanged. Pinned Cloudron 6.0.1 base,
  verified STARTTLS, loopback-only realtime gateway, SSO, mailbox routing and
  help-center domain support are retained.

## [0.2.28] - 2026-11-18

### Added

- Mail has one Compose button at the top of the sidebar, as in Gmail and
  Outlook, with an icon on the collapsed rail.
- Reply like Gmail with plain Reply, Forward and Comment buttons.
- Undo send: a sent reply waits the workspace's undo window, with Undo and
  Send now.

### Fixed

- A reply sent right after its last keystroke is no longer saved back as the
  agent's draft when they leave the ticket.

### Changed

- Update opendesk from `f43d956` to the immutable upstream commit
  `76fa2b1ee17e2ffb2adbcf47825ae287a114f0f0` (issue #121).
- No database migrations. All five Cloudron patches apply unchanged. Pinned
  Cloudron 6.0.1 base, verified STARTTLS, loopback-only realtime gateway, SSO,
  mailbox routing and help-center domain support are retained.

## [0.2.27] - 2026-11-17

### Added

- View a message's original source, with its headers, and copy or download it
  as an `.eml` file.
- Show who an inbound email was written to when that is not the address that
  received it.
- Let an admin limit who may act from a support channel's threads.
- Czech and Chinese translations for the agent web app.

### Fixed

- Knowledge base and changelog images keep working: they are stored as plain
  file paths and served from the help center at `/_help/files/<id>`.
- Plain email replies follow the reader's light or dark theme.
- The active workspace is kept per browser tab.

### Changed

- Update opendesk from `2f08424` to the immutable upstream commit
  `f43d9562a05241b79d3f6d8488ff943ba778ebd6` (issue #115).
- Database migrations 000764 and 000765 run automatically on start.
- All five Cloudron patches apply unchanged. Pinned Cloudron 6.0.1 base,
  verified STARTTLS, loopback-only realtime gateway, SSO, mailbox routing and
  help-center domain support are retained.

## [0.2.26] - 2026-11-16

### Added

- Customer portal sign-in through a SAML 2.0 identity provider, beside OIDC.
- Mattermost as a support channel.
- Collab offered to every workspace, with Gmail sync on push.
- Instance-wide AI agent instructions.

### Changed

- Update opendesk from `cf3a811` to the immutable upstream commit
  `2f08424c33a8c289179f91ed721adbca98bd0100` (issue #112).
- Database migrations 000757, 000758 and 000759 run automatically on start.
- Rebase the forwarding patch onto the new mailbox wizard; the other four
  Cloudron patches apply unchanged. Pinned Cloudron 6.0.1 base, verified
  STARTTLS, loopback-only realtime gateway, SSO, mailbox routing and help-center
  domain support are retained.
- Merge and publication require signed release approval.

## [0.2.25] - 2026-11-15

### Added

- Schedule ticket replies and manage pending sends.
- Import FreeScout conversations with replies, notes and attachments.
- Give feedback on an AI draft before sending it, or after it was discarded,
  replaced or abandoned (notes up to 2,000 characters).
- Select every conversation in a Collab mail folder from a select-all bar.
- Czech for the help center, customer portal, satisfaction survey and chat
  widget.

### Changed

- Update opendesk from `08b28ba` to the immutable upstream commit
  `cf3a811f92ef4aecaa17c3ad01d56f5b056afcfb` (issue #109).
- Database migrations 000750, 000752 and 000756 run automatically on start.
- Retain the five Cloudron patches unchanged (they apply cleanly at the new
  commit), pinned Cloudron 6.0.1 base, verified STARTTLS, loopback-only
  realtime gateway, SSO, mailbox routing and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.24] - 2026-11-13

### Added

- Invite people by email and create a team from the sharing pickers.

### Changed

- Update opendesk from `7a47f44` to the immutable upstream commit
  `08b28ba918f1595644c0b459ac1fd9a3548008be` (issue #105).
- Database migration 000749 runs automatically on start.
- Retain the five Cloudron patches unchanged (none of their files changed
  upstream), pinned Cloudron 6.0.1 base, verified STARTTLS, loopback-only
  realtime gateway, SSO, mailbox routing and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.23] - 2026-11-12

### Added

- Agents choose who an email reply goes to, with the customer's address and
  their Reply-To one click away; replies go to a Reply-To at the sender's own
  organisation.
- Invite contacts to the customer portal, see who has access and remove it.
- A trash for deleted tickets, with who deleted each and a restore for admins.
- IMAP mailboxes read from the folders an admin picks and can keep a copy of
  sent email in a folder on their server.
- Knowledge base articles get addresses under their collection, with old
  addresses redirecting.
- Filter People and Companies by company and custom field, and set or clear a
  custom field on many records at once.

### Changed

- Update opendesk from `b761cc8` to the immutable upstream commit
  `7a47f4459d8f2b35f2fa94a543bb70a29f0afe90` (issue #103).
- Database migrations 000745 to 000748 run automatically on start; the
  upstream iPhone changes are not built here.
- Retain the five Cloudron patches (only `MailboxDetail.tsx`, touched by
  patch 0004, changed upstream, in separate hunks), pinned Cloudron 6.0.1
  base, verified STARTTLS, loopback-only realtime gateway, SSO, mailbox
  routing and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.22] - 2026-11-10

### Added

- Customers can sign in to a brand's help center through the brand's own
  identity provider, start a request with a subject, a message and attached
  files, and admins can set the sign-in per brand.
- Admins can merge two contacts, label, move or delete several people or
  companies at once, and filter People, Companies and Members.
- Live chat: returning visitors see open chats first, chats can go to one
  available teammate with a pop-up, links in replies get short labels, and the
  team sees whether the visitor is still on the page.
- Saved replies can add labels, move or assign the ticket; view sections get
  icons and drag and drop.

### Changed

- Update opendesk from `ce0ff21` to the immutable upstream commit
  `b761cc86f5bb7e20660f1d27d24b40325099e807` (issue #98).
- Ticket search uses one index per source; an optional setting leaves ticket
  numbers out of customer email subjects; Voys call summaries and
  transcripts that arrive with a status are read correctly.
- Database migrations 000738 to 000744 run automatically on start; the
  upstream iPhone changes are not built here.
- Retain the five Cloudron patches (only `MailboxDetail.tsx`, touched by
  patch 0004, changed upstream, in separate hunks), pinned Cloudron 6.0.1
  base, verified STARTTLS, loopback-only realtime gateway, SSO, mailbox
  routing and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.21] - 2026-11-10

### Added

- Contacts can have several email addresses, so mail from a work and a private
  address lands on one contact.
- A *Ready for review* box for conversations with an AI draft waiting for a
  person, with a count and a Mail sidebar row.
- An agent's unsent reply is saved on the server as they write, so it follows
  them to another device and survives a refresh.
- First run asks whether a workspace is a shared inbox, a help desk or both.
- A shared mail account can start with no one added yet.
- The chat widget can be restyled with documented `--opendesk` CSS variables.
- The API can record a ticket message as the customer's own (direction
  inbound), and a company can be created from a contact's Company field.

### Changed

- Update opendesk from `82525df` to the immutable upstream commit
  `ce0ff211b9c442735679740a40d3ec8dc4d0c47c` (issue #96).
- Mail, Pages and settings keep loading while a workspace has Tickets off.
- Database migrations 000732 and 000733 run automatically on start; the
  upstream iPhone changes are not built here.
- Retain the five Cloudron patches (none of their files are touched upstream;
  all apply to `ce0ff21`), pinned Cloudron 6.0.1 base, verified STARTTLS,
  loopback-only realtime gateway, SSO, mailbox routing and help-center domain
  support.
- Merge and publication require signed release approval.

## [0.2.20] - 2026-11-09

### Added

- Pages, upstream's new product beside Tickets and Mail: docs, databases and
  canvases on the wiki's engine, edited together live, with comments, links,
  templates and import and export. It is on by default and switched per
  workspace under *Settings → Pages*. Its live editing uses the existing
  realtime gateway; no new Cloudron addon, port or setting is needed.

### Changed

- Update opendesk from `6a961d4` to the immutable upstream commit
  `82525dfe4246c1cf3800953680f2992a6365c929` (issue #90).
- The wiki grows into a full workspace, members can arrange their own sidebar,
  and wiki embed blocks load players and documents from an upstream allowlist
  (YouTube, Vimeo, Loom, Figma, Google, Miro and others) through the app's own
  Content-Security-Policy.
- Database migrations 000720 to 000730 run automatically on start; the
  upstream iPhone changes are not built here.
- Post-install message and README *Set up*: the admin panel signs in with
  email, an opendesk password and a two-factor code, so a Cloudron sign-in
  account turns on two-factor and sets a password with *Forgot password*
  first. The guide also says to revoke a departing admin with
  `opendesk-cli admin revoke`, since that password works without Cloudron, and
  two Troubleshooting rows cover the panel's sign-in errors (issue #92,
  PR #93).
- Retain the five Cloudron patches (none of their files are touched upstream;
  all apply to `82525df`), pinned Cloudron 6.0.1 base, verified STARTTLS,
  loopback-only realtime gateway, SSO, mailbox routing and help-center domain
  support.
- Merge and publication require signed release approval.

## [0.2.19] - 2026-11-09

### Changed

- Update opendesk from `e1bbe0c` to the immutable upstream commit
  `6a961d4f2c50a376510fae345b7abe9f688da015` (issue #88).
- Mark the email on the web sign-in and sign-up forms as the username so
  browsers save it with the password.
- No database migrations; the upstream iPhone changes are not built here.
- Retain the five Cloudron patches (none of their files are touched upstream),
  pinned Cloudron 6.0.1 base, verified STARTTLS, loopback-only realtime
  gateway, SSO, mailbox routing and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.18] - 2026-11-08

### Changed

- Update opendesk from `3cbd9fa` to the immutable upstream commit
  `e1bbe0c4866f731934624ebec8946226a8199da9` (issue #86).
- Show a mail account as syncing after Sync now until that try ends, and when a
  failing account is tried again; tell a Gmail rate limit on one message apart
  from Gmail refusing every read.
- No database migrations; the upstream iPhone changes are not built here.
- Retain the five Cloudron patches (none of their files are touched upstream),
  pinned Cloudron 6.0.1 base, verified STARTTLS, loopback-only realtime
  gateway, SSO, mailbox routing and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.17] - 2026-11-07

### Changed

- Update opendesk from `b52c9a8` to the immutable upstream commit
  `3cbd9fa0be8186f5be8f1f4f8ee3c1a280ef943a` (issue #80).
- Show each agent's name in full in the Reports per-agent table, in a column
  that stays in view when the figures scroll sideways, and refine Gmail
  category sync, closed-ticket follow-ups and chat read state.
- Include database migrations `000718` and `000719`, applied automatically on
  start. The upstream iPhone changes are not built by this package.
- Retain the five Cloudron patches (all apply unchanged; the only patched file
  touched upstream, `MailboxDetail.tsx`, changes in separate hunks), pinned
  Cloudron 6.0.1 base, verified STARTTLS, loopback-only realtime gateway, SSO,
  mailbox routing and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.16] - 2026-11-06

### Changed

- Update opendesk from `30e9eb5` to the immutable upstream commit
  `b52c9a8a2119eefff4fc0eb294175f838ba2aa99` (issue #77).
- Show the sender's address in the quote line, forward one whole email into a
  side conversation, show each ticket's latest note in the list, and print or
  save a conversation as a PDF.
- Include database migrations `000716` and `000717`, applied automatically on
  start. The upstream iPhone changes are not built by this package.
- Retain the five Cloudron patches (all apply unchanged), pinned Cloudron 6.0.1
  base, verified STARTTLS, loopback-only realtime gateway, SSO, mailbox routing
  and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.15] - 2026-11-05

### Changed

- Update opendesk from `98c7ae1` to the immutable upstream commit
  `30e9eb5e3693bb84ce9638bdf89f1f3e3052dc74` (issue #75).
- Let admins move an existing API key's expiry, later or never with a fresh
  sign-in and earlier at once; record each key's requests for 90 days and
  reorganise the API keys list.
- Let a workspace turn Tickets and Mail on or off, carry linked issue state on
  ticket links, and show internal notes in the app theme.
- Include database migrations `000713` to `000715`, applied automatically on
  start. The upstream iPhone changes are not built by this package.
- Retain the five Cloudron patches (all apply unchanged), pinned Cloudron 6.0.1
  base, verified STARTTLS, loopback-only realtime gateway, SSO, mailbox routing
  and help-center domain support.
- Merge and publication require signed release approval.

## [0.2.14] - 2026-11-04

### Changed

- Update opendesk from `5d99c4c` to the immutable upstream commit
  `98c7ae1a23ed3a7490e2abd10be6e66bd06ef20b` (issue #73).
- Route support-channel tickets by conditions, business hours and copies, and
  choose which threads mirror into the channel.
- Let a workspace turn ticket severity off, removing it from the app and keeping
  AI from setting or suggesting it.
- Include database migration `000712` for support-channel routing, applied
  automatically on start.
- Upstream now carries the Bandit and JOSE dependency locks formerly supplied by
  the advisory patch, so remove that obsolete patch. Retain the five remaining
  Cloudron patches, pinned Cloudron 6.0.1 base, verified STARTTLS, loopback-only
  realtime gateway, SSO, mailbox routing and help-center domain support. The
  upstream iPhone changes are not built by this package.
- Merge and publication require signed release approval.

## [0.2.13] - 2026-11-02

### Changed

- Update opendesk from `3bca4a0` to the immutable upstream commit
  `5d99c4cf5b41cd255712fb5dce5403eaf8aaccf8` (issue #67).
- Keep the desktop badge and notification bell in sync when notifications are
  read or removed in another window or on another device.
- Connect Voys phone accounts, with call details and Voys Intelligence transcripts
  and summaries on the caller's ticket.
- Give Ollie scoped AI procedures selected by their "use this when" descriptions.
  Ticket automations can run a procedure with internal notes, label and priority
  updates, and connected tools without asking for confirmation.
- Include database migrations `000707` and `000708`, applied automatically on start.
- Retain all six Cloudron patches unchanged, the pinned Cloudron 6.0.1 base,
  verified STARTTLS, loopback-only realtime gateway, SSO, mailbox routing and
  help-center domain support. Build dependency manifests and realtime sources are
  unchanged upstream. The upstream iPhone changes are not built by this package.
- Merge and publication require signed release approval.

## [0.2.12] - 2026-11-02

### Changed

- Set `packagerUrl` to this repository so the Community Apps Package link opens it.
  ca.cloudron.io builds the Package link (and the "By" link) from `packagerUrl`
  and ignores `packageUrl`, so the 0.2.11 change had no visible effect
  (marcusquinn/aidevops#36428). `packageUrl` and `minBoxVersion` 10.0.0 are unchanged.
- No change to opendesk itself; it is still at upstream commit 3bca4a0.

## [0.2.11] - 2026-11-01

### Changed

- Set `packageUrl` so the Community Apps Package button opens this repository;
  `packagerUrl` still links the maintainer (issue #60).
- Require Cloudron 10.0.0 (`minBoxVersion`). Cloudron 9 rejects `packageUrl`
  anywhere in `CloudronVersions.json`, so 9.x servers can no longer read this
  catalog. opendesk stays at upstream commit `3bca4a0`; no app change.

## [0.2.10] - 2026-10-31

### Changed

- Update opendesk from `a8bdb2a` to the immutable upstream commit
  `3bca4a0d2146ff95f2a9d53a38f166941a09ba77` (issue #55).
- Let a Collab mail account put Reply all first for everyone answering from it,
  including shared conversations.
- Offer an editable ticket-properties bar above the conversation in Profile →
  Appearance, leaving the details column to start with the customer and panels.
- Remember each member's ticket-list sort order per folder, view and team inbox.
- Let agents fold ticket panel cards and retain their choice across refreshes and
  newer answers, with optional card IDs supplied by integrations.
- Fix Enter and Space on focused buttons and links, and stop ticket-list shortcuts
  taking Enter and arrow keys while a ticket is open.
- Open tickets at the latest message and keep them there while content settles,
  until the agent scrolls up.
- Include database migration `000706`, applied automatically on start.
- Retain all six Cloudron patches unchanged, the pinned Cloudron 6.0.1 base,
  verified STARTTLS, loopback-only realtime gateway, SSO, mailbox routing and
  help-center domain support. Build dependency manifests and realtime sources are
  unchanged upstream. The upstream iPhone changes are not built by this package.
- Merge and publication require signed release approval.

## [0.2.9] - 2026-10-30

### Changed

- Update opendesk from `4440877` to the immutable upstream commit
  `a8bdb2ad02ad131ae70cb0e565f7861d1d635c9d` (issue #50).
- Include skill-based ticket routing: workspace skills, member assignments,
  routing-rule skill requirements and ticket skill requirements for assignment.
- Include a customer ticket portal for customer sign-in, ticket history and replies.
- Sync Gmail inbox categories in both directions.
- Add Ollie summaries, suggested replies, warnings and per-channel settings to
  support channels, respecting ticket visibility.
- Use real links for tickets, contacts and pages in the command menu, ticket list
  and notifications, so they can open in a new tab. Add an optional preference to
  advance to the next ticket after sending and solving, closing or leaving a list.
- Let a workspace disable agents' online-time recording, delete previous records
  and omit online time from the agents report.
- Include database migrations `000702` to `000705`, applied automatically on start.
- Retain all six Cloudron patches unchanged; they still apply to the new pin.
  Keep the pinned Cloudron 6.0.1 base, verified STARTTLS, loopback-only realtime
  gateway, SSO, mailbox routing and help-center domain support unchanged.
- Merge and publication require signed release approval.

## [0.2.8] - 2026-10-29

### Changed

- Update opendesk from `f38d6f7` to the immutable upstream commit
  `44408774119bd64aced7c85288ef17893f87db19` (issue #47).
- Include a phone channel: connect Aircall so every call lands on the
  caller's ticket, with `call_ended` automations, call insight cards and click
  to call.
- Include AI drafts in the Collab composer, and let a `collab:draft` API key
  claim, draft or hand back the longest-waiting Needs action conversation for
  a person to send.
- Include sidebar view sections that fold per member and can be pinned to
  Favorites, per-view icons and colours, and view duplication.
- Let a workspace hide unused statuses from agents' status menus, and put Send
  and solve (or Send and close) on its own button segment.
- Include optional searchable ticket aliases, support-channel routing by
  priority, ticket panels that receive the reader's language, and an Odoo
  logo for panel card links.
- Include import sync fixes: a sync now follows the source's ticket merges,
  label removals and customer moves, keeping labels and customers the team
  set here.
- Upstream adds seven database migrations (000693 to 000701); they run
  automatically on start. No new settings are needed.
- Retain all six Cloudron patches unchanged: none of the files they touch
  changed upstream, including the realtime gateway, so the Hex advisory lock
  (0005) and loopback bind (0006) still apply. The pinned Cloudron 6.0.1
  base, SSO, mailbox routing and help-center domain support are unchanged.
  Desktop and iPhone changes are not built by this package.
- Merge and publication require signed release approval.

## [0.2.7] - 2026-10-29

### Security

- Add `patches/0005-realtime-hex-advisories.patch`, which locks the realtime
  gateway to `bandit` 1.14.1 and `jose` 1.11.13 (issue #41). Upstream
  `realtime/mix.lock` still pins `bandit` 1.13.1 and `jose` 1.11.12, including
  at upstream `main`. Both new versions sit inside upstream's `mix.exs`
  constraints, so only the lock changes, and `mix deps.get` reports no
  advisories after the update.
- All 12 `bandit` advisories are fixed by 1.14.1. Exposure before the fix:
  - Reachable, or potentially reachable, through `/socket` over HTTP/1.1:
    EEF-CVE-2026-111101 (chunked-body memory amplification),
    EEF-CVE-2026-114216 (chunk-extension request smuggling) and
    EEF-CVE-2026-113436 (Content-Length/Host bignum parsing).
  - Reachable through `/socket` WebSockets: EEF-CVE-2026-114213 (1-byte
    continuation frames bypass `max_fragmented_message_size`) and
    EEF-CVE-2026-110314 (frames delivered after a server-initiated close).
  - Not reachable from the app's public domain, because the internal nginx
    speaks HTTP/1.1 to the gateway (`proxy_http_version 1.1`): the HTTP/2
    advisories EEF-CVE-2026-110499, EEF-CVE-2026-111103,
    EEF-CVE-2026-115269, EEF-CVE-2026-108525, EEF-CVE-2026-116078,
    EEF-CVE-2026-109584 and EEF-CVE-2026-108529. Before 0.2.7 the gateway
    listened on all interfaces at port 4000 (upstream `config/runtime.exs`),
    so clients on the Cloudron internal network could reach it directly over
    cleartext HTTP/2. Patch 0006 below closes that path.
- Add `patches/0006-realtime-bind-loopback.patch`, which binds the realtime
  gateway to `127.0.0.1:4000` instead of every interface (issue #45). Only the
  internal nginx reaches it now, through `/socket`, matching the API
  (`HTTP_ADDR`) and NATS (`NATS_LISTEN`), which already listen on loopback.
- All 8 `jose` advisories are fixed by 1.11.13. None were on the gateway's
  code path: it only calls
  `JOSE.JWT.verify_strict(JOSE.JWK.from_oct(secret), ["HS256"], token)`, with
  the key taken from `AUTH_SECRET`, never from the token.
  - Unreachable, no JWE decryption: EEF-CVE-2026-65625 (AES-GCM tag length),
    EEF-CVE-2026-65626 (RSAES-PKCS1-v1_5 padding oracle) and
    EEF-CVE-2026-65627 (JWE zip decompression bomb).
  - Unreachable, no key agreement, key export or asymmetric keys:
    EEF-CVE-2026-65628 (`JOSE.JWK.shared_secret/2` recursion),
    EEF-CVE-2026-65629 (PBKDF2 key-export parameters), EEF-CVE-2026-65630
    (X25519 timing) and EEF-CVE-2026-65631 (RSA JWK modulus factoring).
  - Unreachable, because `verify_strict` accepts only HS256:
    EEF-CVE-2026-65632 (ECDSA signature length).
- opendesk stays at upstream `f38d6f7`. Patches 0001 to 0004, the Cloudron
  6.0.1 base, SSO, mailbox routing and help-center domain support are
  unchanged.
- Merge and publication require signed release approval.

## [0.2.6] - 2026-10-28

### Changed

- Update opendesk from `9cc0b4f` to the immutable upstream commit
  `f38d6f70796f1cd5db1f183ff068bb49e7ff9b3b` (issue #39), which also covers
  `2f4cb73` (issue #34).
- Include ticket panels for Shopify customer details and recent orders, or
  workspace-provided sections from a signed URL.
- Include cross-workspace Spaces, an internal team wiki, public help-center
  changelogs, per-agent reports and German agent translations.
- Include My tickets under each mail account, per-team notification controls,
  reply signature and full-email previews, and a 12-hour or 24-hour clock
  preference.
- Include Front imports, Google Chat support, mailbox sync improvements,
  richer ticket filters and automation actions.
- Include upstream realtime, inbound-email, Ollie, webhook, OAuth and Collab
  trust-boundary hardening, plus fixes for malformed email CSS, inbound NUL
  bytes and downgraded import source links.
- Refresh the context of `patches/0004-hide-forwarding-when-off.patch` for
  upstream's new mailbox sync-start control; its forwarding guards are
  unchanged.
- Retain all four Cloudron patches, authenticated STARTTLS with certificate
  verification, the pinned Cloudron 6.0.1 base, SSO, mailbox routing and
  help-center domain support. Desktop and iPhone changes are not built by
  this package.
- Merge and publication require signed release approval.

## [0.2.5] - 2026-10-25

### Changed

- Update opendesk from `7def3c4` to the immutable upstream commit
  `9cc0b4fa320ef28e70ebddae2ddefe83431427c4`.
- Include ticket replies from members' own Collab addresses, per-mailbox rules,
  a chosen Reply-To and replies brought back to the ticket.
- Include teammate-to-teammate Ollie queries over explicitly shared mail,
  with consent, audience controls and instance-admin settings.
- Include admin session resilience improvements and upstream brand assets for
  email signatures. The upstream iPhone changes are not built by this package.
- Retain all four Cloudron patches, authenticated STARTTLS with certificate
  verification, the pinned Cloudron 6.0.1 base, SSO, mailbox routing and
  help-center domain support unchanged.
- Prepare package source only; no image, catalog entry, release or deployment
  is published by this update.

## [0.2.4] - 2026-10-24

### Changed

- Update opendesk from `06ac9a9` to the immutable upstream commit
  `7def3c4d526c86e797b4682d81c82cd613eea995`.
- Include on-request imports of older Collab mail with resumable checkpoints,
  fair-use storage allowances and message search, plus Gmail and Microsoft
  sync resumption fixes.
- Include per-address and mailbox-alias signatures, folded quoted mail,
  message details and sender warnings, conversation history and files, and
  French translations for the agent interface.
- Include upstream reply undo and deletion markers, credential-key rotation
  support, backup checksums, attachment type detection and support-channel
  workflow improvements. Cloudron continues to manage package backups and updates.
- Retain all four Cloudron patches, authenticated STARTTLS with certificate
  verification, the pinned Cloudron 6.0.1 base, SSO, mailbox routing and
  help-center domain support unchanged.
- Prepare package source only; no image, catalog entry, release or deployment
  is published by this update.

## [0.2.3] - 2026-10-23

### Changed

- Update opendesk from `809b80d` to the immutable upstream commit
  `06ac9a93386acf6ab7ea359e8b1ade3d04d4b30a`.
- Include upstream email and browser notifications for new tickets and
  unassigned replies, plus each address's last-received-mail timestamp and
  notification preference improvements.
- Include Ollie's API-backed resource lookup and changes, improved approval
  cards, and long-text display within the assistant panel.
- Keep platform email on authenticated STARTTLS with certificate hostname
  verification and upstream production transport validation enabled. Retain
  all four Cloudron patches, the pinned Cloudron 6.0.1 base, SSO, mailbox
  routing and help-center domain support unchanged.
- Prepare package source only; no image, catalog entry, release or deployment
  is published by this update.

## [0.2.2] - 2026-10-22

### Fixed

- Platform email (invitations, sign-in links, password resets and
  notifications) timed out in 0.2.1
  ([#25](https://github.com/marcusquinn/cloudron-opendesk-app/issues/25)).
  Cloudron maps the mail server's FQDN to the Docker host, which forwards only
  the STARTTLS relay port, so the SMTPS port was unreachable. Platform mail now
  uses STARTTLS on `CLOUDRON_MAIL_STARTTLS_PORT`. Upstream still verifies the
  certificate against the FQDN, requires TLS and keeps SMTP authentication.
- Without a STARTTLS port from Cloudron, platform email stays on the log driver
  with a start-log warning instead of stopping the app; it never falls back to
  cleartext.
- No change to opendesk itself; it is still at upstream commit `809b80d`.

## [0.2.1] - 2026-10-22

### Changed

- Update opendesk from `f9471ba` to the immutable upstream commit
  `809b80d16bd6a78126d9392ceb203a357e659742`.
- Include upstream session and sign-in hardening, signed inbound email,
  webhook protections and release controls. This is not a claim of independent
  CASA certification for the Cloudron package.
- Include side conversations, browser and Web Push notifications, chat-widget
  voice messages and attachment controls, import threading improvements,
  editing and deleting internal notes, and changing a ticket's contact.
- Include resumable attachment imports, NUL-safe imports, shared reply drafts,
  chat intro settings and Azerbaijani language support.
- Use authenticated implicit TLS for the Cloudron platform-mail relay. Request
  a valid certificate hostname from the sendmail addon and use its SMTPS port;
  upstream's certificate verification and production validation remain enabled.
- Update the pinned Cloudron base to 6.0.1 with its patched CA bundle, retaining
  the Cloudron 9.1 minimum, SSO,
  mailbox routing and help-center domain support. Upstream's installer
  and release tooling are not installed; Cloudron manages package updates.

### Fixed

- Mailbox setup no longer offers email forwarding when the server has no
  inbound route
  ([#20](https://github.com/marcusquinn/cloudron-opendesk-app/issues/20)).
  Missing or disabled connect options never imply forwarding. When no
  receiving method is available, the wizard says so, and an existing mailbox's
  settings no longer offer to switch it to forwarding.

## [0.2.0] - 2026-10-21

### Added

- Help centers on their own domains
  ([#12](https://github.com/marcusquinn/cloudron-opendesk-app/issues/12)). The
  manifest sets `multiDomain`, so the app takes Cloudron alias domains:
  - An exact alias such as `help.example.com` serves the custom domain that a
    brand connects under *Help center → Custom domain*. opendesk's DNS check
    accepts the alias's address record in place of its CNAME, because it
    resolves to the app's own address. With a DNS API provider, Cloudron
    creates that record and only the `_opendesk-verify` TXT record is added by
    hand. With *Manual* DNS, the operator also creates the address record.
  - A single wildcard alias such as `*.help.example.com` sets opendesk's
    `HELP_DOMAIN`, putting every brand's help center at
    `<slug>.help.example.com`. `start.sh` derives it from
    `CLOUDRON_ALIAS_DOMAINS` on every start, so it never names a host Cloudron
    does not route. `HELP_DOMAIN` is now package-owned and ignored in
    `/app/data/env`.
- Cloudron's proxy issues the certificates in place of upstream's on-demand
  Caddy TLS. Aliases carry web traffic only and leave mailbox addresses
  unchanged.
- The start log reports where help centers are served.

### Fixed

- Help centers at `/help/<slug>` showed the opendesk web app. nginx's
  `location /` set its own `proxy_set_header`, which dropped the server-level
  `Host` pass-through, so opendesk saw `Host: opendesk` and never matched a
  help center. All proxy headers are now set once at server level, and the
  package test rejects a `proxy_set_header` inside a `location`. The
  `CF-Connecting-IP`/`True-Client-IP` resets apply again; opendesk ignored
  them anyway because `TRUSTED_PROXY_HOPS=1`.

### Changed

- No change to the opendesk image contents; opendesk stays at upstream commit
  `f9471ba`.

## [0.1.3] - 2026-10-20

### Fixed

- IMAP mailboxes stopped syncing after their first pass. In `bb2b56b` the
  per-mailbox sync job was unique by arguments with River's default states,
  which include `completed`, so a finished sync blocked every later
  one-minute poll until River pruned it (about 24 hours). Upstream `9c7cc1a`
  excludes `completed` and versions the uniqueness key, so existing installs
  resume polling on update.
  ([forum report](https://forum.cloudron.io/post/131294))

### Changed

- Update opendesk from `bb2b56b` to the immutable upstream commit
  `f9471ba9cf3b5d551f34ea23cb1a5c5ca86c0316` (superseding the prepared
  `952cb59` pin before publication).
- Include copying and resending invitation links, plus upstream's admin
  update-status support and its database migrations.
- Include upstream Collab mail accounts, integration sign-in support, and their
  database migrations.
- Name newly connected Gmail accounts from the Google profile, falling back to
  the Gmail send-as name.
- Keep updates managed by Cloudron: upstream's self-host installer and update
  timer are not installed, and the `cloudron-<commit>` binary version disables
  upstream release checks.
- Refresh patch `0004` for upstream's Collab connection options, preserving
  direct-provider receiving and hiding forwarding when no inbound route exists.
- Retain the pinned Cloudron 6.0.0 base image, Cloudron 9.1 minimum, SSO and
  internal mail routing patches.
- Qualification now checks that a mailbox keeps receiving after its first sync.

## [0.1.2] - 2026-10-18

### Changed

- Update opendesk from `898e594` to the immutable upstream commit
  `bb2b56b5cd6df6c501d04d3efaa61519d6cf3237`.
- Include upstream's unified customer email templates, team and agent signatures,
  per-brand email designs and satisfaction emails, live previews and template
  helpers.
- Include integration and import-source logos, updated AI defaults and reply
  guidance, and upstream dependency updates.
- Retain the pinned Cloudron 6.0.0 base image, Cloudron 9.1 minimum, and existing
  SSO and mail patches. Publication and deployment require separate authorization.

## [0.1.1] - 2026-10-18

### Added

- `forumUrl` in the manifest, so the store links the
  [Cloudron forum topic](https://forum.cloudron.io/topic/16150/opendesk-open-source-helpdesk-shared-inbox-live-chat-help-center-with-cloudron-sso-and-cloudron-mail).
  No change to the app image contents; opendesk stays at upstream commit
  `898e594`.

## [0.1.0] - 2026-10-18

### Added

- Cloudron 9.1+ package for opendesk pinned to upstream commit `898e594`: Go
  API, workers and web app with embedded NATS, Phoenix realtime gateway and
  nginx, on the PostgreSQL addon.
- Cloudron single sign-on (`oidc`); first sign-in creates the account while
  password registration stays off (patch 0001).
- Platform email through the Cloudron relay (`sendmail`).
- Mailboxes hosted on Cloudron Mail: IMAP/SMTP settings pre-filled (patch
  0002) and connections routed over the internal network with TLS verified and
  the SSRF guard kept for every other host (patch 0003).
- Mailbox wizard hides forwarding when no inbound route exists and recommends
  Email password (patch 0004).
- `opendesk-cli` wrapper, operator settings in `/app/data/env` with
  package-owned keys protected, generated instance secrets.
- AI setup guide: Anthropic, OpenRouter, any OpenAI-compatible API (NanoGPT
  example), and private local models with LM Studio reached over NetBird.
- Store description, post-install guide, setup README, five listing slides,
  publishing workflow with image and catalog provenance, static package test.
