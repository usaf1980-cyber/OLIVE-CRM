# OLIVE TS CRM user guide

The OLIVE TS CRM tracks every business lead and customer enquiry from first contact until it becomes a proposal or is closed with a reason. Each customer is locked to one owner, every call and visit is logged, and the app chases follow-ups so nothing goes cold.

This guide is for BD staff, managers, executives, the Proposal team and technical contributors.

- **Live CRM, for daily work:** [OLIVE TS enquiry CRM](https://claude.ai/artifact/81M1TfpfpgrfV5YeQfqgHT). Data is shared with the whole team.
- **Demo, for training and trying things out:** [usaf1980-cyber.github.io/OLIVE-CRM](https://usaf1980-cyber.github.io/OLIVE-CRM/). Sample data only, saved in your own browser, with a "Viewing as" switch to try every role. Nothing entered there reaches anyone else.

## Before you start

You need a Claude account and an invitation to the CRM. Open the live CRM link and sign in; the sidebar shows your name and your role.

1. **Get access.** The CRM owner shares the app from its Share menu. Contributor access lets you log and change records. Viewer or Commenter access is read-only. Editors can also change Settings.
2. **Get your role.** The admin sets it under Settings. Anyone not listed works as an Enquiry Owner.
3. **Use it on your phone.** The same link works in a mobile browser, which is the easiest way to capture leads at a site.

| Role | Typical users | What they do in the CRM |
| --- | --- | --- |
| CEO | CEO | Sees everything, including confidential records. Approves bids above PKR 100 million, any KSA enquiry and confidential accounts. |
| EVP Technical Services | EVP | Sees everything. Approves bids of PKR 25 to 100 million, second lock extensions and cross-segment disputes. |
| BD / sales manager | Head of BD, segment heads | Assigns and reassigns, transfers and extends locks, approves bids up to PKR 25 million, reviews failed closures and closed leads. |
| Enquiry Owner | Account managers, BD engineers | Captures leads, logs enquiries, holds locks, logs activity, qualifies and requests bid decisions. |
| Proposal team | Proposal manager, estimators | Accepts or returns handovers of converted enquiries. |
| Technical contributor | Discipline leads, site managers | Adds clarifications and MoM inputs on enquiries they are tagged on. |
| Finance / contracts | Finance, legal | Sees large enquiries (above PKR 25 million) for early commercial review. |

## How a lead moves through the CRM

Every lead ends in one of four places; nothing stays open without an owner and a date.

```mermaid
flowchart LR
    A[Lead captured] --> B["Follow-ups<br/>(a next date every time)"]
    B --> C{Real need?}
    C -- "no: manager confirms" --> X([Lead closed])
    C -- yes --> D[Enquiry logged,<br/>customer locked]
    D --> E[Log activity<br/>and qualify]
    E -- "30 days idle" --> R([Released to<br/>manager queue])
    E --> F{Bid approved?}
    F -- "no-bid or lost" --> Y([Closed as failed])
    F -- bid --> G[Convert to proposal]
    G --> H([Proposal team accepts])
```

A lead is captured and followed up until it is either closed or logged as an enquiry, which locks the customer to its owner. A locked enquiry ends converted and accepted by the Proposal team, closed as failed, or released to the BD manager queue after 30 days without activity.

## Capture leads from a visit or meeting

Log every lead the same day, ideally from your phone before you leave the site, so it is owned and dated from the start. A lead needs far less than an enquiry: about a minute each.

1. Open **Capture lead** in the sidebar.
2. Fill in the visit once: where you were, the date, how the leads came (site visit, office visit, exhibition, phone, referral, walk-in) and the OLIVE TS people present.
3. For each lead, enter the company, contact name, a phone or email, and what they need. Designation, likely service line, priority (Hot, Warm, Cold) and a rough value in PKR are optional.
4. Check **Follow up by**. It defaults to 2 working days ahead; set the date you will really call.
5. Choose **Who follows up**: you, or a colleague better placed to own it.
6. Add a photo of the business card if you have one.
7. For more leads from the same visit, press **Add another lead from this visit**.
8. Press **Save**. Each lead gets a number such as LEAD-2026-0001 and appears under **Leads**.

If the company is already locked by a colleague, a yellow note appears under the company name and **Who follows up** switches to that colleague. Leave it that way unless your BD manager says otherwise, so two people do not approach the same customer.

## Follow up, pass on, convert or close a lead

A lead always has a next follow-up date, and it stays on your list until it becomes an enquiry or a BD manager confirms its closure. Open it from **Leads** or from **My work**.

- **Log follow-up:** record how you contacted them, what happened and the next follow-up date. The next date is mandatory and cannot be in the past.
- **Log as enquiry:** use this when the customer has a real requirement. The enquiry form opens with the lead's details filled in; complete the mandatory fields and save. The lead closes as "Converted to enquiry" and links to the new enquiry.
- **Pass to a colleague:** choose the person, their follow-up date and a note. They are alerted and the lead moves to their list.
- **Close lead:** choose a reason (not a real need, outside OLIVE TS capability, already an enquiry, not interested, could not reach contact, other) and add a comment. A BD manager confirms it or sends it back with a new follow-up date.

The person who captured a lead is told when it becomes an enquiry or is closed, even if someone else followed it up.

The **Leads** page has five views: Mine to follow up, Captured by me, All open (managers), Overdue and Closed. It lists the most overdue first.

## Log an enquiry and lock the customer

Saving an enquiry with all mandatory fields locks the customer to its owner for that service line. Use **New enquiry**, or **Log as enquiry** on a lead.

1. **Account:** start typing the legal name and pick the existing account if it appears. Otherwise enter the name, site, NTN or CR number, sector, country and email domain.
2. **Key POC:** pick an existing contact, or enter name, designation, department, email and mobile.
3. **Enquiry:** choose the service line, source and region, and write the description. Value, currency (PKR or SAR), expected decision date, tender reference and RFQ documents are optional.
4. **Forwarded email (optional):** paste it into "Fill from a forwarded email" to fill the sender, domain and description.
5. **Confidential:** tick it to limit the enquiry to named users and executives.
6. Press **Check duplicates and save**.

The duplicate check runs as you type. It compares the account name (including close spellings), NTN or CR number, email domain and the POC's email and mobile against active locks.

| Result | What it means | What to do |
| --- | --- | --- |
| Red: blocked | This customer is already locked for this service line. The owner and BD manager are told about your attempt. | Contact the owner shown, or raise a lock dispute. |
| Yellow: another service line | A colleague holds this account for a different service line. | You can save; both owners are told. |
| Green: no active lock | The account is free for this service line. | Save. |
| Re-engagement note | The account has earlier failed or expired enquiries. | Save; they are linked so their history is visible. |

The enquiry is numbered automatically, for example ENQ-2026-0001. Key accounts go to their account manager automatically; otherwise routing rules or the person logging it decide the owner. Others searching the account see only "Locked by [owner], since [date], [service line]".

## Keep the lock alive: log every interaction

The lock holds only while you log activity. After 21 days without a logged activity, you and your BD manager are warned. At 30 days the lock is released to the BD manager's queue.

1. Open the enquiry and press **Log activity**.
2. Choose the type: call, email, meeting, site visit, MoM, clarification or note.
3. Enter the date, attendees, summary and next step. For site visits, add the location and photos.
4. Add action items, one per line, as: what | owner | due date. For example: `Send revised scope | me | 2027-01-08`. The owner is "me" or a colleague's name as listed under Settings.
5. Save. The 30-day clock resets.

On the enquiry page you also have these tabs:

- **Timeline:** every activity and system event, newest first. The account page shows the same across all its enquiries.
- **Action items:** mark them done. Owners are reminded the day before and on the due day; overdue items alert the Enquiry Owner.
- **Contacts:** add stakeholders with a role (decision maker, technical, procurement, finance, influencer). A change of primary POC needs a reason and is logged.
- **Documents:** RFQs, drawings and scope documents from the enquiry and its activities.
- **Technical team:** tag discipline leads, who can then read the enquiry, add clarifications and MoM inputs, and upload files.
- **Audit:** who changed what and when. Nothing is ever deleted.

The first contact with the POC should be logged within 2 working days. On day 3 the BD manager is alerted.

## Qualify, get a bid decision and hand over to the Proposal team

An enquiry reaches the Proposal team only after its qualification is saved, a bid is approved at the right level and the owner converts it.

1. **Qualify.** Open the **Qualification and bid** tab and tick what is true: scope clear, budget, decision maker identified, timeline known, within OLIVE TS capability. Enter the estimated value and margin, then **Save qualification**. The status becomes Qualifying.
2. **Request a decision.** Press **Request bid** or **Request no-bid** and write a justification. The approver is chosen automatically by value, as in the table below.
3. **Approval.** The approver sees a banner on the enquiry and an alert, with a reminder after 2 working days. They approve or send it back with a reason. An approved no-bid closes the enquiry as failed.
4. **Convert.** After an approved bid, the owner or BD manager presses **Convert to proposal** and adds a handover note. This creates a proposal record (PRP-2026-0001) carrying the account, contacts, documents, MoMs and history. The lock stays with the owner.
5. **Handover.** The Proposal team presses **Accept handover** or **Return handover** with a reason within 2 working days. On day 3 the BD manager is alerted. A returned handover goes back to the owner as Qualifying.

| Estimated value | Approver |
| --- | --- |
| Up to PKR 25 million | BD / sales manager |
| PKR 25 to 100 million | EVP Technical Services |
| Above PKR 100 million, any KSA enquiry, or a confidential account | CEO |

SAR values are converted to PKR for this at the rate set in Settings.

## Close, transfer, extend or dispute a lock

Every change to a lock needs a written reason and is recorded in the audit trail.

| Action | Who can do it | How it works |
| --- | --- | --- |
| Close as failed | Owner requests; BD manager confirms | Choose a reason code (no budget, price, lost to competitor, outside capability, no-bid, customer cancelled, no response, duplicate) and a comment; name the competitor if lost. On confirmation the lock is released and the account is free again. |
| Transfer lock | BD manager or executive | Choose the new owner and give a reason. The full history moves with the enquiry. |
| Extend lock | First extension: BD manager. Further ones: EVP or CEO | An enquiry may stay locked 90 days. An extension adds 60 days by default, with a written reason. You are warned 10 days before the limit. |
| Raise a dispute | Any user, on someone else's lock | Write your claim. The BD manager decides within 3 working days; a dispute between segments goes to the EVP. Upholding it transfers the lock to you. |
| Reassign from queue | BD manager | Locks released for inactivity or the 90-day limit land in the BD manager queue (Enquiries, BD manager queue tab). Reassigning starts a new lock, unless someone else has locked the customer since. |

## Alerts and your daily routine

Alerts appear only inside the app, on **My work**, with a count in the sidebar; there are no emails yet. Open the CRM at the start of each working day. Red alerts are urgent, gold ones are warnings and green ones are for information.

| Event | Who is alerted | When |
| --- | --- | --- |
| Lead follow-up due or overdue | Lead owner | On the due day, then daily |
| Lead not followed up | BD manager | 3 days overdue |
| Lead still open | BD manager | 30 days after capture |
| Lead converted or closed | Person who captured it | Immediately |
| New enquiry or lead assigned | New owner | Immediately |
| Duplicate attempt blocked | Owner, BD manager, the person who tried | Immediately |
| No first contact with the POC | Owner, then BD manager | Day 2, escalated day 3 (working days) |
| No activity on a lock | Owner and BD manager | Warning day 21, release day 30 |
| Lock nearing its limit | Owner and BD manager | 10 days before |
| Action item due or overdue | Action owner, then Enquiry Owner | Day before, then after the due date |
| Bid decision awaiting approval | Approver | Immediately, reminder after 2 working days |
| Converted to proposal | Proposal team, BD manager | Immediately |
| Handover not accepted | Proposal team, then BD manager | Day 2, escalated day 3 |
| Failed closure, lead closure or dispute | BD manager | Immediately |

**Owners, each morning:** clear red alerts; make the calls due today and log them; log yesterday's meetings and visits; tick off done action items.

**BD managers, each morning:** answer approvals, closures and disputes; check escalations and the BD manager queue; once a week, review the lock register for idle locks and the Overdue leads view.

## Reports, search and Excel export

The **Reports** page opens with the executive dashboard; every report shows only what your role may see.

- **Executive dashboard:** open enquiry value in PKR, conversion rate, average days to first contact and to proposal, the share of open locks active in the last 14 days, and the top 10 open enquiries by value.
- **Conversion funnel:** enquiries received, qualified, converted and failed or expired, by month.
- **Failure analysis:** failed enquiries by reason, competitor, sector and value lost.
- **Speed by owner** and **activity per owner per week**, plus the most active accounts.
- **Leads:** leads captured, open, overdue, converted and closed per person, with the share that became enquiries.
- **Enquiry register** (Enquiries page) and **Lock register:** filter by status, service line, segment, region and owner.
- **Audit trail:** every change to leads, enquiries, locks and accounts.

**Search:** the box at the top finds accounts, contacts, enquiries and leads by name, NTN or CR, email, phone, ENQ or LEAD number. A locked account shows who holds it.

**Export:** press **Export to Excel (CSV)** on any register or report and open the file in Excel. If the browser blocks the download, the data is copied instead; paste it into Excel.

## For admins: settings, roles, routing and import

Only Editors of the app can change Settings; changes apply to everyone at once and are recorded in the audit trail.

1. **Add the team.** In Settings, under Team and roles, search for each colleague, pick their role and, for BD managers, the segments they cover (leave empty for all). Add yourself too.
2. **Check the rules.** Lock scope (account plus service line, or whole account), warning and release days (21 and 30), maximum lock period (90 days), extension length (60 days), reminder and escalation days, and the lead follow-up, escalation and stale-lead days.
3. **Check the thresholds.** BD manager limit (PKR 25 million), EVP limit (PKR 100 million) and the SAR to PKR rate.
4. **Edit the lists.** Service lines, source channels, sectors, regions, failure reason codes, lead sources and lead closure reasons, one per line.
5. **Set routing rules.** For example, Fertilizer in Punjab goes to a named owner. Key accounts always go to their account manager first: open the account, tick Key account and choose the manager.
6. **Import existing data.** On **Import**, paste rows copied from Excel with a header row (Account, Site, NTN, Sector, Country, Region, Domain, Contact, Designation, Department, Email, Mobile, Role), or choose a CSV file. Possible duplicates are unticked; review them, then press **Import ticked rows**.

## Limits of this version

This is a pilot version; check these limits before relying on it for everything.

- No Microsoft 365 sign-in or Outlook email capture: paste important emails into an activity or use "Fill from a forwarded email".
- No email notifications: alerts show only in the app, so open it daily.
- The day-30 release and other timed rules run when someone opens the app, not at a fixed time.
- Roles and confidential records are enforced by the app, not by the database; only Settings is locked to Editors.
- Colleagues outside your Claude organization can only view, unless invited as Editors, and Editors from outside can upload only photos.
- The database holds about 25,000 records in total, enough for a pilot but not for the full planned size.
- There is no PDF export; use Excel (CSV) or print from Excel.
- Records cannot be deleted. Close or reassign them instead, so the history stays complete.
