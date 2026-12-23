# Admidio for a School Parent Association: Architecture Assessment

| | |
|---|---|
| Date | 2026-12-24 |
| Assessed code | This repository, `master` at `2430efb77`, Admidio **6.1.0 Beta 1** (`system/bootstrap/constants.php`) |
| Use case | Greek Parent Association (Σύλλογος Γονέων και Κηδεμόνων), 100–300 families, 5–10 Board users |
| Method | Static reading of source code and official documentation. Nothing was installed or run as an application. |

**Labels.** **Verified**: confirmed in source code or official documentation. **Partial**: some of the capability exists, with important gaps. **Unverified**: not enough evidence. Text marked *Recommendation* or *Assumption* is judgement, not evidence.

---

## 1. Executive summary

Admidio is a good base for the member registry, Board access, document archive and events. It has no treasury, no structured meeting or decision records, and no tasks.

1. **Most of the need is configuration, not code.** Registry, roles, documents, events, announcements and audit history all exist natively. *(Verified)*
2. **There is no native money ledger.** A role can carry a contribution amount, but the core stores no payment, expense, receipt link or balance. *(Verified)*
3. **The advertised Membership Fee plugin (6.1.0) is built for Admidio 5.** Admidio 6 needs the plugin's version 7, which is still a beta on an unreleased branch. *(Verified)*
4. **That plugin tracks fees but is not a ledger.** It keeps one fee and one paid date per person, and its manual says to delete the fees at year end. *(Verified)*
5. **Residents should not be used.** It calls classes that this branch no longer contains, and it is an invoicing and payment-gateway product. *(Verified)*
6. **This checkout is not a production version.** The latest stable release is 5.0.20; 6.0 is at beta 3; this branch is a 6.1 beta. *(Verified)*
7. **Greek is nearly complete here but was not in earlier versions.** Two core strings are missing on this branch, against 308 in 6.0.0-beta.3 and 570 in 5.0.20. Wording needs review, and Greek PDF export is probably broken. *(Verified, except PDF: Partial)*

**Recommendation.** Start with a configuration-only pilot using fictional data, and keep the treasury in a spreadsheet stored in a restricted folder. Build one small cashbook plugin only if the Board confirms that the spreadsheet is not enough. Do not build meetings or tasks modules now.

---

## 2. Capability matrix

| Requirement | Native Admidio support | Existing plugin support | Remaining gap | Recommended approach |
|---|---|---|---|---|
| Parent/member records | **Verified**: contacts, custom profile fields, CSV/spreadsheet import | Not needed | None | Configure |
| Family as one unit | **Partial**: person-to-person relationships, or one role per family | **Partial**: Membership Fee "family roles" | No family entity | One contact per family; second parent as fields or a linked contact |
| Membership status | **Verified**: role membership with start and end dates | Not needed | None | Configure a "Μέλη" role |
| Subscription obligation | **Partial**: amount and period on a role, information only | **Verified**: Membership Fee calculates a fee per person | No history per year | Profile fields per school year |
| Payments and payment dates | **Partial**: only through custom profile fields | **Partial**: one paid date per person | No partial payments, method or history | Fields first, cashbook later |
| Income, donations, expenses | None | None suitable | Entire capability | Spreadsheet first, then custom plugin |
| Receipts | **Partial**: files in restricted folders | None suitable | No link from receipt to transaction | Folder with naming rule, linked later by the plugin |
| Balance and reports | None | None suitable | Entire capability | Spreadsheet first, then custom plugin |
| Board meetings | **Partial**: events with participation | None found | No meeting record type | Events in a Board-only category |
| Agendas and minutes | **Partial**: files only | None found | No structure or approval state | Document templates and a folder per year |
| Decision history | **Partial**: announcements or files | None found | No decision number, vote or status | Numbered register document |
| Tasks | None | None found | Assignee, deadline, status | Table in the minutes, or any simple tool the Board already uses |
| Events and participation | **Verified**: sign-up, limits, deadlines, comments | EventAttendanceTracker (optional) | None for basic use | Configure |
| Volunteer assignments | **Partial**: event participants and leaders | Arbeitsdienst: not suitable | No shifts or duties | One event per shift if needed |
| Event finances | None | None suitable | Entire capability | "Event" column in the cashbook |
| Document archive | **Verified**: folders with role-based view and upload rights | Not needed | No versioning found | Configure |
| Board handover | **Partial**: dated memberships, audit log | None found | No handover workflow | Written checklist |
| Role-based permissions | **Verified** | Not needed | No dedicated finance right | Configure roles; the plugin defines its own right |

---

## 3. Detailed findings

### 3.1 Version status

- **Verified.** `system/bootstrap/constants.php` declares 6.1.0 with beta number 1 and requires PHP 8.2 or later.
- **Verified.** [Upstream releases](https://github.com/Admidio/admidio/releases) list 5.0.20 (2026-12-12) as latest, and 6.0.0-beta.3 (2026-12-19) as a pre-release.
- **Verified.** `SECURITY.md` lists both 5.0.x and 6.0.x or later as supported.
- **Verified.** The checkout has no `vendor/` directory. It must be built with Composer or replaced by a release package before it can run.

*Recommendation:* use official release packages for real data. Keep this fork for study and plugin development.

### 3.2 People, roles and memberships

**Verified.**

- `src/Users/Entity/User.php` holds contacts. A contact does not need a login, which suits families who are only recorded.
- Custom fields are defined in `src/ProfileFields/Entity/ProfileField.php`. Types include text, date, decimal, checkbox and dropdown (`src/UI/Presenter/ProfileFieldsPresenter.php`).
- `src/Roles/Entity/Role.php` and `src/Roles/Entity/Membership.php` manage roles and dated memberships. `Membership::getSqlValidCondition()` treats a membership as valid only between its start and end dates, and `User::checkRolesRight()` uses it. **Board rights therefore lapse automatically when a term's end date is reached.**
- `Membership::stopMembership()` contains a guard so that the administrator role is not left without a member.
- Lists are configurable (`src/Roles/Entity/ListConfiguration.php`) and export to XLSX, ODS, CSV and PDF (`modules/groups-roles/lists_show.php`).
- Contacts can be imported (`src/Users/Service/ContactImportService.php`, `modules/contacts/import.php`).

### 3.3 Families

**Partial.** There is no family or household entity.

- `src/Users/Entity/UserRelation.php` links two contacts. Default types include parent/child, spouse and cohabitant (`Installation::createUserRelationTypes()` in `src/InstallationUpdate/Service/Installation.php`). Administrators can add types in `modules/userrelations/relationtypes.php`.
- Relationships are pairs, not groups. They carry no address, fee or payment.
- A relationship type can grant edit rights over the related person (`urt_edit_user`, evaluated in `User::hasRightEditProfile()`). Leave this off.
- Linking a child requires a contact record for the child. The association does not need that for subscriptions.

Options:

| Option | Benefit | Cost |
|---|---|---|
| **A. One contact per family**, second parent in extra fields | Simplest; one row equals one subscription | Second parent cannot log in or receive role e-mail separately |
| **B. Two contacts**, linked by a relationship | Both parents are real contacts | The subscription must be recorded on only one of them |
| **C. One role per family** | Works with the plugin's family roles | 100–300 extra roles to maintain |

*Recommendation:* A, with B only where both parents need their own access or e-mail.

### 3.4 Contributions are not payments

**Verified.** `rol_cost` and `rol_cost_period` are columns of the roles table (`install/db_scripts/db.sql`). Core code only edits, displays, exports and logs them (`src/UI/Presenter/GroupsRolesPresenter.php`, `modules/groups-roles/lists_show.php`). No table in `install/db_scripts/db.sql` stores payments, invoices or transactions.

**A usable no-code alternative.** Create a profile field category "Συνδρομές", visible only to the Treasurer and Board, with fields for each school year:

- `Συνδρομή 2026-27: ποσό` (decimal)
- `Συνδρομή 2026-27: ημερομηνία πληρωμής` (date)
- `Συνδρομή 2026-27: τρόπος` (dropdown: μετρητά, τράπεζα)

This keeps earlier years, which the plugin does not. It still records only one payment per year and is not a ledger. `ProfileField::isVisible()` enforces category visibility, but contacts who are allowed to see their own profile may still see their own values (`ProfileFields::isVisible()`).

### 3.5 Documents

**Verified.**

- Folders have separate view and upload roles, stored through `src/Roles/Entity/RolesRights.php` (`folder_view` is checked in `File::getFileForDownload()`).
- `File::getFileForDownload()` in `src/Documents/Entity/File.php` checks rights on every download, and `File::readData()` blocks files of other organizations.
- `Folder::isViewable()` lets anyone see a folder marked public, and lets documents administrators see everything.
- `DocumentsService::uploadFile()` refuses to overwrite an existing file name, checks file extensions and limits size (default 3 MB, `documents_files_max_upload_size`). Phone photos of receipts may exceed that.
- `adm_my_files/.htaccess` denies direct web access. **This protects files only on Apache-compatible servers.** Nginx needs an equivalent rule.

**Partial.** The `files` table has no version, approval or retention columns, so minutes stored here have no signed or approved state.

### 3.6 Events, announcements, forum and messages

- **Verified.** `src/Events/Entity/Event.php` supports participation, participant limits and deadlines. Participants are kept through a role attached to the event (`dat_rol_id`, `src/Events/ValueObject/Participants.php`), which distinguishes leaders from members.
- **Verified.** Events, announcements and forum topics check visibility through their category (`Event::isVisible()`, `Announcement::isVisible()`, `Topic::isVisible()`). A Board-only category is enough to separate Board content.
- **Verified.** The events table has no cost, budget, agenda or minutes columns.
- **Verified.** `src/Messages/Entity/Message.php` stores sent messages with attachments. The Board can keep using Viber and e-mail and ignore this module.

### 3.7 Inventory as a substitute

**Partial.** The Inventory module has custom fields, a responsible person (`KEEPER`), a status and a retired state (`src/Inventory/ValueObjects/ItemsData.php`). It could be bent into a task or expense list. *Recommendation:* use it only for real equipment. The labels would confuse Board members, and it calculates no balance.

### 3.8 Audit history

**Verified.**

- `src/Changelog/Service/ChangelogService.php` and `src/Changelog/Entity/LogChanges.php` record field-level changes.
- Changes to contact data, users, memberships and relationships are logged by default. Changes to **roles, folder permissions, folders and files are not** (`src/Preferences/Service/PreferenceDefinitions.php`). Turn these on.
- The log is an audit aid, not accounting evidence. Administrators can change its settings.

### 3.9 Plugin architecture

**Verified.**

- Admidio 6 plugins need a `plugin.json` manifest (`src/Infrastructure/Plugins/Plugin.php`). `plugins/hello-world/README.md` is a full working reference.
- Plugins can supply pages, classes, language files, templates, settings, overview widgets, preference panels, CLI commands and versioned database scripts.
- The `component_visible` and `component_administrable` filters in `src/Components/Entity/Component.php` let a plugin define its own right without changing core tables.
- `ChangelogService::registerCallback()` lets a plugin register its own tables for audit history.
- `PluginLoader::guardPluginScript()` does not guard folders without a manifest. Old-style plugins stay directly reachable and must check their own permissions.
- Removing a plugin runs its `uninstall.sql` and destroys its data. **Disabling keeps the data.**

---

## 4. Membership Fee plugin (Mitgliedsbeitrag)

Sources: [repository](https://github.com/rmbinder/Mitgliedsbeitrag), [official documentation](https://www.admidio.org/dokuwiki/doku.php?id=en:plugins:mitgliedsbeitrag). Source inspected: `v6.1.0` (`28ae4dd`) and branch `v7.0` (`d160222`). Plugin paths in this section refer to that repository.

### 4.1 Compatibility

| Plugin version | Target | On this branch |
|---|---|---|
| 6.1.0 (released 2026-12-03) | Admidio 5, stated in `index.php` and the documentation | **Not suitable.** No `plugin.json`, so the plugin manager treats it as invalid. |
| 7.0.0-beta.5 (branch `v7.0`, no release) | `>=6.0 <7`, PHP `>=8.2` | **Manifest accepted; runtime Unverified.** |

**Verified for 6.1.0:**

- This repository's own `Plugin::read()` rejects it: "The manifest plugin.json is missing."
- `system/membership_fee_overview.php` uses `Admidio\Infrastructure\Plugins\Overview`, which does not exist here.
- Its other core classes do exist here, so its main pages might run if copied in by hand. That is unsupported and untested.

**Verified for 7.0.0-beta.5:**

- `Plugin::read()` accepts the manifest.
- Every core class it references exists in `src/`.
- All its PHP files pass a syntax check under PHP 8.5.

These checks do not prove that it works. Installation, calculations, templates and both database engines remain untested.

### 4.2 Fee calculation

**Verified** in `modules/recalculation.php` (v7) and `system/recalculation.php` (v6).

- Fees come from the amount and period on each role. Roles are classed as fixed, age-based or family.
- A role is a family role when its name starts with a configured prefix (`beitragsrollen_einlesen()`).
- One family member becomes the payer: the role leader if there is one, otherwise the first member with an IBAN, otherwise effectively the last member read. **Without IBANs, a leader must be set for each family.**
- Partial-year calculation follows the **calendar year**, not the school year. Annual and one-time fees are not prorated, so a flat annual fee avoids this problem.
- Fees are rounded down to whole euros by default (`beitrag_abrunden`).

### 4.3 Payment tracking

**Verified.**

- The fee and paid date are profile fields (`FEE`, `PAID` plus the organization ID). The core allows one value per user and field (`install/db_scripts/db.sql`).
- `payments.php` sets or clears one paid date for the selected people. It records no amount received, method, reference or receipt.
- The v7 manual (`docs/en/09-workflow.md`) instructs users to delete calculated fees at the end of the year before the next collection.
- Earlier values may survive in Admidio's change log, but the plugin has a setting that suspends that log during bulk updates.

It is therefore **contribution tracking with SEPA export, not a transaction ledger**. It has no expenses, donations, balance or partial payments.

### 4.4 Fit with the association

| Model | Fit |
|---|---|
| Flat annual fee per family | Works without family roles: assign one paying parent per family to one fee role |
| Discounts by number of children | Several fee roles, or multiplier roles |
| Partial payments or arrears across years | Not supported |
| Cash and bank transfer | Paid date only |

Much of the plugin is SEPA direct debit: mandates, IBAN checks and bank files. The association probably does not need it *(Assumption)*. The plugin also creates IBAN and other bank fields, which should stay empty.

### 4.5 Permissions

**Verified.**

- Both versions create an access role with `rol_edit_user = 1`. **Everyone in that role can edit all contacts**, not just fees. Review this after installation.
- In 6.1.0, if no role is set under "Visible for", every logged-in user can open the plugin (`isUserAuthorized()`). Version 7 restricts that case to administrators, according to its changelog.

### 4.6 Greek translation, updates and maintenance

- **Verified.** Neither version has `languages/el.xml`. Adding one is a self-contained job of about 600 strings (607 in v7, 588 in v6.1.0, roughly 5,300 English words in the latter). It can be contributed upstream.
- **Verified.** The plugin is actively maintained: 465 commits, recent releases and recent merged contributions. Most commits come from one person.
- **Verified.** Moving from plugin 6.x to 7 involves a changed folder name and a takeover procedure described in its README.
- **Verified.** Version 7 refers to a companion "cashbook" plugin (`DEPENDENT_PLUGINS` in `src/Service/Installation.php`). **No public repository or index entry for it was found.** Ask the maintainers before building one.

**Verdict:** optional. For a flat fee, the profile fields in section 3.4 are simpler and keep history. Reconsider when version 7 is stable and only if fee rules become complex.

---

## 5. Residents and other plugins

### 5.1 Residents

Source: [adhi-software/residents](https://github.com/adhi-software/residents), v1.1.1 (`027f42f`). Paths refer to that repository.

**Verified.**

- **It cannot run on this branch.** It creates `HtmlPage`, `HtmlForm` and `HtmlTable` objects. Those classes exist in Admidio 5.0.20 but not here. It also has no `plugin.json`, and its README lists only Admidio 5.0.x.
- **It has a real invoice and payment model**, with separate tables for invoices, items, payments and gateway transactions. That is closer to accounting than Membership Fee. It still has no expenses, general income or cash balance.
- **Its scope is much larger than needed**: PayPal and CCAvenue gateways, a mobile REST API, device registration and API keys. Its roughly 21,700 lines of PHP exceed Membership Fee's 18,000.
- **Some actions lack CSRF protection.** `charges/delete.php` and `devices/reset.php` change data on a GET request without a token check. Payment deletion does check one.
- **Paid invoices are not immutable.** Deleting an offline payment removes its rows, although a history table is kept.
- **Maintenance signals are limited**: 72 commits, last push 2026-07-09, 2 stars, no licence file (file headers state GPL-2.0). Languages are English and Tamil.

**Verdict: do not use.** It is useful only as a reference for modelling payments.

### 5.2 Others worth knowing

| Plugin | Relevance | Status |
|---|---|---|
| [Language Overrides](https://www.admidio.org/dokuwiki/doku.php?id=en:plugins:language-overrides) | **Useful.** Corrects Greek wording without editing core files | 0.1.1, Admidio 6 |
| [EventAttendanceTracker](https://github.com/MightyMCoder/EventAttendanceTracker) | Optional: attendance at events or meetings | Default branch is 2.0.0-beta.1 for Admidio 6 |
| [Written Communication](https://github.com/Fasse/admidio-written-communication) | Optional: letters from templates | 5.0.0, Admidio 6 |
| [Arbeitsdienst](https://www.admidio.org/dokuwiki/doku.php?id=en:plugins:arbeitsdienst) | Not suitable: bills missed work hours, German only, needs Membership Fee | 2.0.0, tested with Admidio 5 |

These were checked from documentation and manifests, not reviewed in depth. The [official plugin index](https://www.admidio.org/dokuwiki/doku.php?id=en:plugins:index) and GitHub searches showed no plugin for cashbooks, tasks or minutes.

---

## 6. Greek localization

**Verified.**

| | English strings | Missing in Greek |
|---|---|---|
| This branch | 2,444 | **2** (`SYS_FOLDER_TREE_WIDTH`, `SYS_REQUEST_TOO_LARGE`) |
| 6.0.0-beta.3 | 2,438 | 308 |
| 5.0.20 | 1,764 | 570 |

- Greek is registered in `languages/languages.php`. All bundled plugins except the `hello-world` example include `el.xml`. Greek country names and Select2 texts are also present.
- Variable placeholders such as `#VAR1#` match the English file throughout.
- Missing strings fall back to English, so gaps do not break pages.

**Quality needs review.** Several strings read like unreviewed machine translation:

| Key | Current Greek | Problem | Suggested |
|---|---|---|---|
| `SYS_GROUPS_ROLES` | Ρόλοι Groups & | Broken text in a main menu item | Ομάδες & Ρόλοι |
| `SYS_CONTACTS` | Επικοινωνίες | Means "communications" | Επαφές |
| `SYS_CHANGE_HISTORY` | Αλλαγή ιστορικού | Means "change the history" | Ιστορικό αλλαγών |
| `SYS_CONTRIBUTION` | Συμβολή | Not the term for a fee | Συνδρομή |

Files in `adm_my_files/languages/` override core texts (`src/Infrastructure/Language.php`), so corrections survive updates.

**PDF export: Partial, probably broken for Greek.** `src/Infrastructure/PdfDocument.php` uses Helvetica. The bundled metrics in `libs/pdf-fonts/core/helvetica.json` contain no Greek characters, and `libs/pdf-fonts/README.md` says these fonts lack full Unicode coverage. PDF output was not generated, so test it early. XLSX and browser printing are the likely alternatives.

**Usability.** The theme uses Bootstrap 5 with a mobile viewport and Greek page language (`themes/simple/templates/index.tpl`), and Admidio can be installed as a web app. A practical Greek-first setup is realistic if the Board disables unused modules and fixes the main labels. Actual mobile usability is **Unverified**.

---

## 7. Security and operations

This is not a penetration test or a certification.

### 7.1 Access control

- **Review the default Board role.** `INS_BOARD` (`src/Organizations/Entity/Organization.php`) can edit all contacts, view all lists and e-mail everyone. Its membership is visible to all logged-in users. It does not get document administration. *(Verified)*
- **Several modules are reachable by visitors by default.** Events, documents, announcements and the forum default to value 1, which includes people who are not logged in. What they see then depends on category and folder visibility. Online registration is also on. Set modules to registered users (2) or off (0), and disable registration. *(Verified)*
- **Two-factor authentication is supported but off by default**, and the minimum password strength defaults to 1 on a scale of 0–4. *(Verified)*
- **Administrators see everything.** Keep two administrators, and use separate accounts for each person.

*Recommended roles:*

| Role | Access |
|---|---|
| Διαχειριστής (2 people) | System administration |
| ΔΣ | Board events, minutes, decisions, member list |
| Ταμίας | ΔΣ access plus the finance folder and subscription fields |
| Εξελεγκτική Επιτροπή | Read-only finance folder, only during an audit |
| Μέλη | Registry only, no login initially |

### 7.2 Personal data

- **Do not create contact records for children.** If fees depend on the number of children, store only a number.
- Collect only name, phone, e-mail and subscription status. Avoid IBAN, birthday and address unless there is a stated purpose.
- The change log keeps old values, and by default it keeps them indefinitely (`changelog_retention_days` is 0). Choose a retention period deliberately. *(Verified)*
- Finance files can contain names and bank details. Restrict them like the registry.
- GDPR duties, including privacy notice, legal basis, retention and hosting contract, need confirmation by a competent person. *(Unverified)*

### 7.3 Backups

- **Verified.** `src/Infrastructure/Backups.php` creates database backups, with optional AES-256 encryption. PostgreSQL needs `pg_dump`.
- **A database backup does not contain the uploaded documents.** Back up `adm_my_files/` as well.
- By default, backups are stored in `adm_my_files/backups/` on the same server, and none are deleted automatically. Copy them elsewhere.
- Test one full restore before entering real data, then once a year.

### 7.4 Updates

- Security updates matter because the system will be online. Someone must own this task.
- Before each update, check that every installed plugin supports the new version. The Membership Fee case shows how a major release can break plugins.
- Do not run core modifications in production. Each one can conflict with later upstream updates.

### 7.5 E-mail and hosting

- **Verified.** E-mail uses PHP mail by default and supports SMTP. Password resets and notifications depend on it. An association-owned SMTP mailbox is better than a personal one and needs no Google account.
- **Verified.** Requirements are modest: PHP 8.2 or later and MariaDB, MySQL or PostgreSQL. Docker is optional.
- *Recommendation:* ordinary managed PHP hosting with HTTPS and automatic backups, in the association's name. A self-managed server adds work without benefit here.

### 7.6 Needs separate verification

Server and TLS configuration, blocked access to `adm_my_files/`, e-mail delivery, permission tests with real role accounts, a restore test, and a security review of any plugin before use.

---

## 8. Proposed minimal MVP

**Goal:** the current Board can find members, see who has paid, and hand over its records. Configuration only.

| # | Item | How |
|---|---|---|
| 1 | Registry | One contact per family, imported from a cleaned spreadsheet |
| 2 | Subscriptions | Restricted fields for the current school year, plus a saved list of families and payments |
| 3 | Treasury | One yearly spreadsheet: date, type, category, event, amount, method, receipt number, running balance |
| 4 | Receipts | Restricted folder per year, named by receipt number |
| 5 | Minutes and decisions | Folder per year, one template, one numbered decision register |
| 6 | Meetings | Events in a Board-only category |
| 7 | Tasks | Action table at the end of each set of minutes |
| 8 | Handover | One-page checklist: accounts, roles, bank, documents, backup test |

**Suggested folders:** `Καταστατικό`, `Πρακτικά`, `Αποφάσεις`, `Οικονομικά` (Treasurer and Board only), `Παράδοση-Παραλαβή`.

**Switch off:** forum, photos, inventory, weblinks, registration and private messages.

**Leave out:** parent logins, online payments, SEPA, children's records, Residents, and custom modules.

**Pilot success criteria (with fictional data):**

- The Treasurer records a payment on a phone without help.
- An account with only the Μέλη role cannot open Board or finance content, including by direct link.
- An expired Board membership loses access.
- A backup is restored successfully, including documents.
- Greek labels are understandable, and at least one Greek export format works.

---

## 9. Recommended architecture

### 9.1 Version choice

| Option | For | Against |
|---|---|---|
| **5.0.20 stable** | Production release; matches plugin 6.1.0 | About one third of Greek strings missing; old plugin system; a major upgrade follows |
| **6.0 when stable** | New plugin system; more complete Greek | Still beta, with no confirmed release date |
| **This branch (6.1 beta)** | Best Greek coverage | Development code, not for real data |

*Recommendation:* pilot on the newest 6.0 beta with fictional data and go live on **6.0 stable**. If the Board needs to start before then, use 5.0.20 without plugins. Do not enter real data on a 6.1 beta, because moving back to an older database version is not a supported assumption.

### 9.2 Native module or plugin

`.agents/skills/admidio-native-development/SKILL.md` says core features belong in native code unless a plugin is requested. That suits work intended for the Admidio project itself. This case is different: the features are local, and the fork must keep receiving upstream updates.

| | Native module in this fork | Plugin |
|---|---|---|
| Files touched | Core schema, update scripts, constants, component rights, changelog, languages | Its own folder |
| Upstream updates | Merge conflicts, including colliding update step IDs | Independent, if public interfaces stay stable |
| Hosting | Must deploy the fork | Works with official releases |
| Data on removal | Stays | Deleted by the uninstall script |
| Main risk | Permanent fork maintenance | The plugin system is new and may still change |

**Use a plugin for local features.** Choose a native module only for a feature proposed to, and accepted by, upstream Admidio. `.gitignore` excludes unofficial plugins, so a custom plugin belongs in its own repository.

### 9.3 Approach per capability

| Capability | 1. Configure | 2. Extend a plugin | 3. Build | Choice |
|---|---|---|---|---|
| Cashbook | Spreadsheet in restricted folder | No suitable base; ask about the "cashbook" plugin | Small plugin | **1 now, 3 if needed** |
| Meetings, minutes, decisions | Events, folders, register | None found | Possible plugin | **1** |
| Tasks | Table in the minutes | None found | Not justified for 5–10 people | **1** |
| Handover | Dated roles and checklist | None found | Not justified | **1** |

### 9.4 If a cashbook plugin is approved

*Recommendation, not a specification.* Keep one plugin with one main table.

- **Transaction:** date, direction, amount, category, account (cash or bank), description, optional contact, optional event, optional receipt file, school year.
- **Amounts** as fixed-precision decimals or integer cents, never floating point. The core's `rol_cost` is a float and should not be copied.
- **Corrections** by reversing entries. Do not edit or delete entries in closed years.
- **Receipts** reuse Documents & Files, so existing download checks apply.
- **Rights** through the plugin's own role setting and the `component_visible` and `component_administrable` filters, checked again on every save and download.
- **Integration:** `Entity` classes, the CSRF-protected form workflow, `ChangelogService::registerCallback()` for audit history, and `languages/el.xml` from the start.
- **Reports:** balance per account, totals per category and year, XLSX export.
- **Excluded:** double-entry accounting, bank connections, invoices, tax reporting and online payments.

---

## 10. Risks, unknowns and questions

### 10.1 Risks

| Risk | Impact | Response |
|---|---|---|
| Running a beta with real data | High | Wait for 6.0 stable, or use 5.0.20 |
| One volunteer maintains everything | High | Two administrators, written handover, managed hosting |
| Documents missing from backups | High | Back up database and `adm_my_files/`; test a restore |
| Default settings expose content | High | Apply section 7.1 before adding data |
| Poor Greek wording discourages users | Medium | Correct the main labels during the pilot |
| Greek PDF export fails | Medium | Test early; use XLSX or browser print |
| Custom code outlives its author | Medium | Start without code; keep any plugin small |
| Plugin and core versions diverge | Medium | Minimise plugins; check before updating |

### 10.2 Unknowns

- Runtime behaviour of any plugin, and of this branch, was not tested.
- The release date of Admidio 6.0 and Membership Fee 7 is unknown.
- The state and licence of the referenced "cashbook" plugin are unknown.
- Greek PDF output and mobile usability were not tested.

### 10.3 Questions for the Board

**Subscriptions**
1. Is the fee per family, per parent or per child? Are there discounts?
2. Does the year follow the school year? Are partial or late payments accepted?
3. Are payments mostly cash or bank transfer?

**Treasury**

4. What records do the bylaws, the audit committee and Greek law require? Must there be an official printed or stamped cash book?
5. How many transactions are there per year? If fewer than about 200, is a spreadsheet enough?
6. Who may see individual payment details: the Treasurer only or the whole Board?

**Governance**

7. Must minutes be kept in a signed book, and what is their official form?
8. How long is a Board term, and who is responsible for handover?
9. How long must minutes, receipts and member data be kept?

**Data and operations**

10. Is there any real need to record children's names or classes?
11. Who owns the domain, hosting and e-mail account, and who pays for them?
12. Who will be the two administrators?
13. Will parents ever need to log in, or is this only for the Board?

---

## Appendix: checks performed

- Read core source, database schema, default preferences and the project's development skills.
- Compared plugin class references with `src/`, and parsed plugin manifests with this repository's `Plugin::read()`.
- Ran PHP syntax checks on both external plugins, in a temporary folder outside the repository.
- Compared Greek and English language files by script; wording was sampled, not fully reviewed.
- Read the official Admidio plugin documentation and public GitHub data on 2026-12-24.
- Did **not** install Admidio or a plugin, run the test suite, generate exports or test in a browser.
