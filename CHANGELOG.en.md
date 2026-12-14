# Changelog

This file records version updates for Smart Finance Tracker.

## [1.34.5] - Dec-14 2026
- Fixed the streak pop-up overflowing its card on phones, now scrolling inside the card

## [1.34.4] - Dec-13 2026
- Improved the edit, deactivate and delete buttons on payment method cards, now shown as icons
- Improved spacing in payment method cards, with roomier detail lines
- Fixed the split settlement card showing two divider lines when there is payment history

## [1.34.3] - Nov-13 2026
- Improved category trends in Spending Analysis to sort by this month's spending, matching the dashboard order
- Improved the close button on every pop-up, now a white line × outside the card's top-right corner
- Improved spacing in every pop-up, now consistent across all of them
- Improved settings section titles with a highlighter-style background
- Improved the payment method add button, now a + beside the section title
- Fixed custom range export and the year view dropping the newest transactions beyond 1,000
- Fixed newer trips missing transactions when trips cover more than 1,000 in total
- Fixed the stale rate notice not appearing when the rate source stops returning a currency

## [1.34.2] - Nov-03 2026
- Added a category donut at the top of the trip detail, listing each category's amount and share
- Improved spending analysis labels, showing amounts as "Average" while headline sentences keep "usual", with shorter Chinese descriptions
- Improved the monthly chart by writing the average on the dashed line and keeping only that month's amounts in tooltips
- Removed the "Added from outside the dates" label in the trip detail

## [1.34.1] - Oct-30 2026
- Added an ⊖ button to exclude a large purchase from Spending Analysis, leaving it out of this month and your usual
- Improved trips in Spending Analysis to show as cards, four per row, with the number of days, daily average and top three categories
- Improved adding and removing trip expenses with ⊕/⊖ buttons
- Improved adding expenses to a trip so the next one moves into place and you can keep adding
- Improved the note on the first Spending Analysis card to just count trips and large purchases
- Fixed split groups missing from the trip detail category filter, so expenses synced from split groups couldn't be added

## [1.34.0] - Oct-30 2026
- Added a desktop Spending Analysis page comparing this month with your usual month, and showing which categories drive the difference
- Added a line chart of a category's recent months when you open it in Spending Analysis
- Added a list of this month's large purchases in Spending Analysis, with a threshold amount you can set
- Added trips to Spending Analysis, showing what each trip cost in total
- Added a prompt to create a trip when you spend in a foreign currency several days in a row
- Added a 3-month, 6-month and 1-year switch for how Spending Analysis works out your usual, with the bar chart showing those months
- Added a start month setting to Spending Analysis; months before it are left out of your usual
- Added last year's spending for the same month to Spending Analysis
- Added arrows to step to the previous or next month in Spending Analysis
- Improved dropdown arrows to be slightly smaller, and no longer touching the border in Settings
- Fixed the missing dropdown arrows in the account form
- Fixed charts not switching colors right away when you change the theme
- Fixed Esc also closing the dialog underneath when one dialog is opened on top of another
- Fixed the pie chart and payment breakdown briefly showing the wrong content when returning to the dashboard from another page

## [1.33.0] - Oct-27 2026
- Added time, exchange rate and fee columns to the CSV export, after the existing columns
- Added the next actual charge date to the subscription list, so a day-31 subscription shows the month end in short months
- Added the recorded time next to the date in the transaction detail
- Added a recorded-time column to the transaction list on desktop
- Added account deactivation, so a cancelled card keeps its history and statistics but leaves the transaction and subscription pickers
- Added a dashboard notice when any currency's exchange rate has not been updated for more than 3 days
- Added a "Leave group" action so non-owners can unlink themselves from a split group
- Added the overseas toggle to split-synced transactions, with the fee recalculated from the new amount on each re-sync
- Added the source split group to the transaction detail
- Improved the account deletion prompts, suggesting deactivation when transactions exist and dropping the outdated note about removing the account link
- Improved the account balance row, with the currency menu moved before the amount
- Improved on-screen conversion rates, which now refresh after each daily rate update instead of waiting a fixed 24 hours or a page reload
- Improved the manage-members dialog so non-owners see that only the owner can rename unlinked members
- Improved member renaming so only the group owner can rename unlinked members
- Improved split re-syncing to keep the name, category and note you changed in your ledger
- Improved the message for amounts above the recordable limit, now in plain words and matching the CLI
- Improved the example placeholders in the split and subscription forms to follow the interface language
- Fixed group members being able to add someone else's account to their split group
- Fixed a currency possibly staying on an old rate after the anomaly guard rejected a new one
- Fixed split push notifications being forgeable by group members
- Fixed a split settlement being converted to the group currency with the previous day's exchange rate
- Fixed automatic subscription charges in foreign currencies using the previous day's rate, by scheduling them after the daily rate update
- Fixed a backdated foreign-currency expense being converted to TWD at today's rate
- Fixed an offline foreign-currency entry keeping its cached conversion instead of being recomputed at its own date's rate when it synced
- Fixed a non-owner renaming an unlinked member seeing a success message while nothing was saved
- Fixed CSV exports letting items or notes starting with =, +, - or @ run as formulas in Excel
- Fixed the account deletion guard missing split-synced transactions linked only by account
- Fixed the app getting stuck on the error page when the browser blocks all site storage
- Fixed clearing a subscription's renewal day and saving showing a raw database error
- Fixed the credit usage alert not recalculating after deleting a card expense from search results
- Removed the unused per-user exchange rate defaults seeded for new accounts

## [1.32.4] - Oct-16 2026
- Fixed the category menu in the transaction form sometimes emptying when the settings panel was opened, until the page was reloaded

## [1.32.3] - Oct-09 2026
- Added a currency for account balances, with each expense converted to it before being deducted
- Improved how fast split groups open and new split expenses save, cutting the wait roughly in half
- Improved how quickly the transaction form switches to your default currency after signing in
- Improved how fast foreign-currency and edited transactions save
- Fixed a transaction occasionally being recorded twice when the connection dropped while saving
- Fixed the transaction time staying at when the form was opened if it was left open before saving
- Fixed an expense recorded right after setting an account balance not being deducted from it

## [1.32.2] - Oct-03 2026
- Added the current balance beside each payment method in the breakdown, so a tracked account no longer needs opening
- Added drag-to-reorder to payment method management, which the payment menu in the transaction form follows
- Improved the payment breakdown to keep listing an account that tracks a balance in a month with no transactions
- Fixed the edit and delete buttons hidden under a transaction card flashing into view while scrolling the mobile list quickly
- Fixed freeze cards not being granted the moment a logging streak reached the threshold
- Fixed expenses missing from the category chart when their category name is also used by income, such as Other in both default sets
- Fixed the chart's percentages being inflated by leaving those expenses out of the total

## [1.32.1] - Sep-22 2026
- Added per-expense sync checkboxes in the split sync details; an unchecked expense is removed from your ledger right away and stays out on later syncs
- Improved how the transaction details show amounts, with the exchange rate beside the foreign amount and the foreign transaction fee folded into the TWD total, so the view no longer fills a phone screen
- Improved the position and size of the balance dogs on the phone dashboard
- Improved the transaction list column widths so category names show more characters; year view drops the year from dates unless search results span years
- Improved the edit and delete buttons in the transaction list, which now appear only when you hover over a transaction, leaving more room for item names
- Improved foreign-currency amounts in the transaction list, which drop the decimals past a thousand so long amounts are no longer cut off; smaller amounts still show them
- Fixed transaction details hiding the payment method of a split-synced transaction after one was filled in
- Fixed categories, payment methods and dates in the transaction list being cut off without an ellipsis when they don't fit

## [1.32.0] - Sep-19 2026
- Added a crying dog on the balance card when the balance is negative
- Added a dog illustration in the middle of the category chart
- Improved split sync so each split expense becomes its own ledger transaction, keeping the expense's date, the group name as its category and the expense's own note; a group now appears directly in the category chart, with editable transactions behind it
- Improved the split sync notice to flag any change, such as an edited note or date, rather than only a different total, and to drop the before/after amounts when the total is unchanged
- Improved the transaction list column widths so long original-currency amounts stay on one line, with the extra space going to the item name
- Improved transactions without a payment method, such as those from split sync, to show a dash in the transaction list instead of a blank cell
- Improved the payment breakdown to list transactions without a payment method under "Unspecified" instead of folding them into "Other"
- Improved the dog illustrations on the dashboard and in the streak modal with new artwork, including a new one for total days
- Improved the category chart colors of eight themes, drawn from each theme's own hues and easier to tell apart across the usual five or six categories
- Fixed re-syncing a split group moving its transaction to today, which threw monthly and yearly totals off
- Fixed split-synced transactions showing a Chinese category and note in the English interface
- Fixed longer labels sitting flush against their values in transaction details in the English interface
- Fixed the current year being unselectable in the period picker before its first entry, or until a refresh after it
- Fixed logging out while offline clearing unsynced entries and stopping notifications on that device even though the logout itself failed
- Fixed screen readers announcing the Year in Review card progress in Chinese in the English interface
- Fixed multi-currency split settlements keeping the exchange rate from when the app was opened, even days later
- Fixed a dropped connection while creating a split group possibly leaving a group you own but cannot sync because you are not a member
- Fixed split repayments marked between midnight and 8 a.m. Taiwan time being dated the previous day
- Fixed transactions created by split sync and subscription auto-charges showing a time 8 hours behind
- Fixed no notice appearing when today's charge failed to save while adding a subscription
- Fixed auto-charged subscriptions without a category being filed under the Chinese "其他" in the English interface
- Fixed the expense and balance dogs not resizing for phone and tablet screens

## [1.31.1] - Sep-15 2026
- Added a display currency setting, so dashboard amounts and totals can be shown in a foreign currency
- Added an original-currency view for transactions, with a quick toggle at the top right of the transaction list
- Improved the settings page by renaming the Categories tab to General and gathering language and currency settings into one list
- Improved expandable settings sections to show the current setting on the right while collapsed (e.g. "Daily at 20:00", "7 items")
- Improved notification settings to save instantly, without a save button
- Improved the empty subscriptions tab with a hint and an add button in one card
- Fixed large amounts on the desktop stat cards overlapping the dog illustrations
- Fixed the streak modal not appearing for the first entry of the day after a missed day
- Fixed the milestone title in the streak modal (e.g. day 30) appearing a day late
- Fixed a manually chosen reminder timezone being switched back to the device's timezone

## [1.31.0] - Sep-13 2026
- Added the Maple appearance theme and chart color scheme
- Added foreign transaction fees: set a rate on a credit or debit card, and ticking "Overseas" when recording adds the fee to that entry's TWD amount
- Improved the category column in the transaction list so the color dot sits clear of the card edge and four-character categories fit on mobile
- Improved the hover highlight in the category and payment breakdown lists so its rounded corners line up with the dividers
- Fixed the category in the mobile transaction details sitting indented and in a smaller font than the other fields
- Fixed Escape leaving the confirm dialog open and closing the window behind it instead

## [1.30.0] - Sep-10 2026
- Added automatic syncing of offline entries when the app returns to the foreground, with no need to reopen it or tap "Pending sync"
- Added the exchange rate to foreign-currency split expenses when expanded; older expenses got their rate from this update and are marked "estimated"
- Improved offline syncing to work from any page, so a reconnect while you are on the split page still sends them
- Improved the category detail view on desktop so a note shows about twice as much text
- Improved spacing in the category and payment breakdown lists so the color dot no longer sits flush against the card edge
- Improved the default payer when adding a split expense to be you instead of always the group's creator
- Improved a refresh inside a split group to stay on that group instead of going back to the group list
- Improved the browser back button inside a split group to return to the group list instead of leaving the split page
- Fixed the note column drifting out of line when an amount ran to four or five digits
- Fixed a device still receiving an account's notifications after it logged out, including for whoever logs in next; signing back in restores them automatically
- Fixed removing a member from a split group always failing
- Fixed the converted amount of foreign-currency split expenses changing every day with the exchange rate, which left a leftover balance after settling up; they now use the rate on the expense date, and older expenses stay at the rate from this update

## [1.29.0] - Sep-09 2026
- Added a balance for cash and other non-credit accounts: it counts down with spending and never resets automatically, and can be corrected any time from the account's balance view
- Added day grouping to the transaction list: each day's date and total now sit outside the card as a heading instead of being a table row; year view still lists every transaction in order, ungrouped
- Added a "Subscription" badge on auto-billed transactions
- Added automatic links for URLs in a note: open one from the transaction detail in a new tab, or in your default browser when running the app from the home screen; links in a split expense note are written by group members, so opening one asks you to confirm the destination first
- Improved the category dot color in the transaction list to match the pie chart's palette instead of using a separate one
- Fixed the streak reminder modal showing once per device instead of once per day across all devices

## [1.28.0] - Sep-06 2026
- Added a month/year toggle to the overview: see a whole year of income, spending, categories and payment methods at once, with exports following the same period; the app remembers which view you were last using
- Added paging to the transaction list: 50 rows per page instead of one long scroll, and changing a column filter takes you back to page 1
- Added payment method details: every row in the payment breakdown opens — credit cards show this period's transactions below the credit limit, other methods open their own detail view
- Added data hints to the period picker: years with no transactions are dimmed and disabled, months with no spending are dimmed but still open so you can check whether you forgot to record something
- Improved the category breakdown: the chart colors now sit next to the amounts and the duplicate legend row is gone
- Improved the detail lists: dates use tabular figures so item names line up, and switching the sort slides each row to its new place instead of flashing the whole list
- Improved the account area in the desktop sidebar: hovering the avatar when collapsed, or the email when expanded, shows the full address, so you can tell which account you are signed in as either way and a truncated email is still readable; clicking the avatar now opens a logout menu instead of going straight to logging out
- Improved the category and credit card modals on mobile: short ones are now centered instead of floating against the top edge
- Improved the add-transaction card on mobile: tighter spacing between fields and the note field is now collapsible, starts collapsed and remembers how you last left it, so the whole card including the save button fits on one screen
- Fixed the row divider curling up at both ends when hovering a breakdown row
- Fixed a transaction row flickering nonstop while a swipe was held halfway on mobile; split expenses and group cards are fixed the same way, and a swipe cut short by the system no longer sticks half-open

## [1.27.1] - Sep-05 2026
- Improved splitting for currencies without decimals, such as TWD and JPY: shares are now whole numbers (100 split three ways is 34/33/33), so the individual shares in an expense always add back up to the total
- Improved who absorbs the leftover when an amount does not divide evenly: it is now spread one unit each and rotates between expenses, instead of always falling on whoever created the group
- Improved settlement amounts: for currencies without decimals the suggested transfers are now whole amounts you can actually hand over, always rounded up on the payer's side so whoever fronted the money is never left short; paying them settles the group, and the few cents overpaid are not turned back into a new debt
- Renamed “Group Notifications” to “Device Push” in notification settings: it is the master push switch for the device, so turning it off also stops credit card reminders; the credit card section now warns when push is off
- Fixed the expense amount and the individual shares being able to disagree: an equal split saved straight from an unconfirmed expression in the amount field stored the wrong shares silently (off by up to half the amount), and a custom split let a cent of drift through; both modes now verify the shares add up before saving, and the CLI's fixed-amount syntax was tightened to match
- Fixed the auto-allocated amounts for other members showing the wrong figure while an arithmetic expression was being typed into a share field, which then failed the total check on save
- Fixed entering too many digits for a split amount surfacing a raw database error; it now tells you the amount is over the recordable limit
- Fixed a negative arithmetic expression in a split amount field silently clearing the field with no explanation; it now restores the previous amount and says why
- Fixed removing a split group member also deleting their shares and repayments from existing expenses, leaving those records unbalanced and the person who fronted the money short; only members with no records can be removed now, and removal asks for confirmation first

## [1.27.0] - Sep-04 2026
- Added edit and delete to the transaction detail view: change or remove an entry from wherever you opened it, instead of having to find its row in the table first
- Added sorting to the category drill-down: switch between date and amount to spot the largest entries in a category at a glance
- Improved hover on the category and payment breakdown lists: the text no longer shifts, and the highlight now extends slightly to each side instead of hugging the text
- Fixed a crafted link being able to send you to an off-site address after login; you now always land back inside the app
- Logging out now also clears the offline data kept in the browser, so the next person on a shared device cannot see your entries; if any transactions have not synced yet, you are warned how many before they go
- Hardened split notifications: their text is now built from the expense and member records in the database, so a group member can no longer put their own wording into everyone’s notifications
- Logging out of the command line tool now also revokes the session on the server; revocation covers the whole account, so the web app and other devices need to sign in again
- Raised the minimum password length from 6 to 8 characters when signing up or resetting; existing passwords keep working until they are next changed
- Fixed the delete-group and remove-member buttons showing for members who are not the group owner: pressing them never actually worked, but the screen showed the item as removed until the next refresh

## [1.26.0] - Sep-03 2026
- Added split expenses to the command line tool: view split groups, add and edit split expenses, log repayments, and see per-member totals with settlement suggestions from the terminal
- Added a category drill-down: click the pie chart, a legend item, or a category row in the category breakdown to see that category's transactions for the month, with the count and share of monthly spending; click any entry for full details

## [1.25.0] - Sep-02 2026
- Added pinning for split groups: pin frequently used groups to the top of the list; pins are visible only to you and sync across devices
- Hardened split security: joining a group now always requires invite code verification, and member lookups are scoped to the caller's own groups
- Hardened scheduled job security: subscription auto-entry and credit card payment reminders now only accept calls from the system scheduler
- Hardened split invite codes: codes are longer and now require sign-in to look up; existing codes were regenerated, so old invite links and codes no longer work and need resharing (members who already joined are unaffected)
- Hardened split sync security: syncing to your personal ledger now verifies that the matching transaction and account both belong to you
- Fixed credit card payment reminders never actually being sent (enable credit card notifications in settings to receive them)
- Fixed users who had not enabled credit card notifications still receiving credit usage alerts

## [1.24.0] - Aug-31 2026
- Fixed needing a manual refresh to see updated credit limits and payment methods after editing accounts or categories in settings
- Added a command line tool: log and review transactions from the terminal, or have an AI assistant do it for you
- Added a "Command Line Tool" page in settings with setup, sign-in, and common commands (desktop only)

## [1.23.1] - Aug-29 2026
- Hardened scheduled job security: exchange rate updates and streak reminder emails now only accept calls from the system scheduler
- Fixed the streak reminder schedule being recorded as failed every day (the reminder emails themselves were sent correctly)

## [1.23.0] - Aug-27 2026
- Added a time field to transactions: set a time when adding or editing an entry; same-day transactions now sort by date and time instead of entry order
- Fixed automatic exchange rate updates being stuck, leaving foreign-currency entries converted at stale rates
- Fixed the reminder time wheel displaying a different time than the one actually saved

## [1.22.0] - Aug-25 2026
- Added drag-to-reorder for categories: drag to rearrange category display order in settings
- Added income/expense totals for searches: the stat cards show total income, expense, and balance for matching results (covering every match, not just the display cap)
- Added Hong Kong dollar (HKD) as a currency option
- Improved category editing: the transaction form's category menu now updates instantly after adding, renaming, deleting, or reordering
- Fixed a newly added currency not appearing on devices that had already loaded the app, caused by a stale cached currency list

## [1.21.2] - Jul-12 2026
- Added a push reminder when a subscription charge is skipped because the exchange rate is unavailable
- Improved transaction export: now a menu offering the current month, search results, or a custom month range as CSV
- Improved the cross-month search hint: shows the true total when matches exceed 200, and export still includes every match
- Improved custom split: unfilled members' placeholder amounts now match what is actually submitted, including the rounding remainder
- Strengthened split security: unauthenticated requests can no longer write member records via an invite code
- Fixed custom split amounts exceeding the total leaving other members with negative shares
- Fixed the missing-rate split error listing multiple currencies with a Chinese separator in the English UI

## [1.21.1] - Jul-11 2026
- Improved push notification and reminder email content for multi-language display
- Improved custom split: auto-split remainders no longer block submission with a total mismatch
- Fixed the longest streak possibly showing less than the current streak after freeze cards bridged missed days
- Fixed subscription charges and split sync possibly using a 1:1 exchange rate when none is available
- Fixed an interrupted split expense add potentially leaving an expense without shares
- Fixed re-synced ledger transactions keeping their old date, causing report drift
- Fixed split-bill error messages not following the interface language (Chinese text appearing in the English UI)
- Fixed the dashboard requiring a manual refresh to show a subscription's same-day charge
- Fixed an older offline preference choice possibly overwriting a newer one from another device
- Fixed credit usage over-counting the previous cycle in shorter months when the due day falls at month end

## [1.21.0] - Jul-10 2026
- Added cross-month transaction search to the transaction list
- Added CSV export for the transaction list, covering the current month or search results
- Improved the credit card spending status hint shown when viewing a month other than the current one
- Improved cross-month browsing by adding a quick "return to current month" button
- Fixed language/theme preferences being overwritten by stale data due to an async refresh race after switching

## [1.20.0] - Jul-09 2026
- Added a lock for the current year's Year in Review, showing a "coming at year end" message with a quick link back to past years until the year wraps up
- Added streak freeze cards: a missed day no longer breaks your logging streak when you have a card, and you earn cards automatically as your streak grows
- Improved the Year in Review dashboard banner to only appear in Jan-Feb the following year, prompting users to check out last year's recap

## [1.19.0] - Jul-09 2026
- Added offline support: the app now opens, shows last-seen data, and lets you record transactions while offline, syncing automatically once reconnected
- Added share/export for Year in Review story cards: save any card as an image to share or download
- Added cross-device sync for language and theme preferences: settings now follow your account
- Added a language switcher on the login page so you can choose your language before signing up
- Added a forgot password flow: a "Forgot password?" link on the login page lets users reset their password via email
- Improved loading performance for the dashboard, yearly review, and split pages
- Improved streak reminder delivery performance: batched checkin and email lookups and now filters out users without reminders enabled directly in the database, avoiding timeouts as user count grows
- Fixed the changelog unread indicator potentially breaking when the version number wasn't manually kept in sync, now reads the latest version directly
- Fixed transactions potentially disappearing silently when offline storage is full, and capped how many offline snapshots are kept
- Fixed a brief chance of seeing the previous user's data right after switching accounts
- Fixed subscription due-date checks possibly disagreeing with the backend on devices outside the Taiwan timezone
- Fixed the sidebar and bottom nav showing some labels (Home, Split, Year Review, Change log) in English even after switching to Chinese
- Fixed the language toggle button showing the target language instead of the current one
- Fixed Year in Review's month highlights losing a grid cell when only one month in the year has records, now shows a placeholder card instead

## [1.18.0] - Jul-06 2026
- Added Year in Review: swipeable story cards with annual totals, category rankings, top purchases, consistency stats, and best/overspent months, plus year-over-year income and expense comparison
- Added KRW support for split-bill currencies and exchange rate updates
- Added default currency setting in categories options for transactions and subscriptions
- Added split group archiving: archive inactive groups to hide them from the list and make them read-only
- Added yearly billing cycle for subscriptions with configurable renewal month
- Improved foreign currency display: zero-decimal currencies (e.g. JPY, KRW, TWD) no longer show unnecessary decimals
- Improved Year in Review copy, and fixed best/worst month labels showing incorrectly when the balance sign flips
- Strengthened account security: prevented unauthorized split group ownership changes and improved backend API authentication
- Fixed foreign currency transactions silently recorded at 1:1 rate when exchange rate is unavailable; now shows an error prompt instead
- Fixed editing a transaction sometimes overwriting the original TWD amount with today's exchange rate
- Fixed subscription billing dates appearing one day early in Taiwan timezone (UTC+8)
- Fixed subscription panel not loading expense categories correctly on open
- Fixed split expense and purchase dates showing a day off in some timezones
- Fixed credit card billing cycle calculation for billing days 29-31 in short months
- Fixed notification settings potentially leaking across accounts after switching users

## [1.17.2] - Jul-03 2026
- Improved cross-timezone streak reminders: auto-sync device timezone, full IANA timezone picker, and fixed missed reminders when traveling due to date-only dedup

## [1.17.1] - Apr-27 2026
- Improved desktop English transaction form title and check-in button layout to prevent wrapping and overflow

## [1.17.0] - Apr-19 2026
- Added zh/en language switching with app-wide localized strings and early html lang/data-lang from storage
- Fixed transaction detail modal crashing due to incorrect React hook ordering
- Fixed UserAvatar dropdown inert handling to clear React development DOM warnings

## [1.16.1] - Apr-04 2026
- Fixed transaction history table header and column alignment
- Fixed category and payment handling when editing split-bill transactions synced to the ledger

## [1.16.0] - Apr-03 2026
- Added split member renaming: tap to edit your own or unlinked members' display names in Manage members
- Improved add-expense calculator: better scroll to keep the field above the keypad; tap outside inputs to dismiss
- Added split-to-ledger sync: one-tap sync with unsynced/status/update flows
- Added split share detail view: inspect synced snapshots from both split page and transaction detail
- Improved split check-in integration: auto-upsert check-in when adding today's split expense

## [1.15.1] - Mar-29 2026
- Added group settings modal: edit group name, settlement currency and default recording currency, and allow linked members to update group settings

## [1.15.0] - Mar-29 2026
- Added optional default expense currency when creating a split group (independent of settlement currency)
- Improved add expense: custom split can auto-sum shares into the total, with physical keyboard support for the calculator
- Improved mobile scrolling: reliable clearance above the bottom tab bar and scrollbars that show while scrolling

## [1.14.1] - Mar-29 2026
- Improved add-expense calculator keypad: opening it scrolls the active field into view and reserves bottom space so inputs stay visible
- Improved split list on mobile: padding for the bottom tab bar and repositioned sticky tab-bar actions; app shell uses dynamic viewport height

## [1.14.0] - Mar-28 2026
- Added a split calculator keypad for entering expressions in expense amount and custom share fields.

## [1.13.1] - Mar-28 2026
- Improved split input experience: amount and custom share fields now support expression input.
- Improved mobile gesture interaction: refined direction detection between vertical scrolling and horizontal swipe.

## [1.13.0] - Mar-28 2026
- Improved split experience by extracting the join-group page, adding per-member spending summary and expandable records, and reorganizing split-related styles

## [1.12.1] - Mar-27 2026
- Fixed login not redirecting back to the intended page (e.g. when opening a split-bill group link)
- Improved split input UX on mobile: amount and custom share fields now use numeric keypad input
- Improved split list visuals: removed top-card rounded corners for a more consistent style

## [1.12.0] - Mar-26 2026
- Added credit card push alerts in Notification settings: payment due reminders and usage threshold warnings (requires push notifications)
- After recording or deleting a transaction on a credit card account, usage is rechecked and a push is sent when above your threshold

## [1.11.1] - Mar-24 2026
- Improved settings: moved “Check-in Reminder” and “Group Notifications” into “Notification Settings,” with collapsible subsections
- Improved theme settings: refined the theme picker and theme shuffle layout, with a collapsible shuffle section
- Improved mobile settings accordion: only one section opens at a time, and it auto-scrolls to the opened content
- Improved check-in reminder time wheel: reduced height and simplified layout to save space on small screens
- Improved settings tab layout: adjusted spacing between sections for easier reading

## [1.11.0] - Mar-23 2026
- Added new appearance themes and chart color schemes: Lavender, Orange Soda, Peach, Lime
- Added Web Push notifications for split-bill groups (enable via Settings → Group Notifications)
- Fixed changelog sometimes displaying outdated content
- Improved dashboard UX: transactions refresh immediately after deletion with background refresh to reduce flickering
- Improved split-bill group data loading performance
- Improved Graphite theme check-in calendar and streak circle visuals
- Improved random theme list layout and checkbox styling
- Fixed changelog unread indicator and check-in state interfering between multiple accounts
- Fixed payment method deletion to check for existing transactions and display a count warning
- Fixed transaction detail amount display to use currency prefix

## [1.10.0] - Mar-22 2026
- Added Dawn appearance theme (Rose Quartz × Serenity)
- Improved changelog loading stability to reduce stale or failed content
- Fixed some pages not applying the selected theme correctly
- Added Soda appearance theme
- Dawn theme now uses diamond 💎 icon instead of flame for streak
- Improved sidebar active state (when changelog / settings are open) and default expanded appearance section in settings
- Fixed duplicate theme initialization

## [1.9.0] - Mar-21 2026
- Added unread indicator for changelog (sidebar and bottom nav)
- Added appearance theme settings: random theme rotation with configurable frequency and theme pool
- Improved Graphite theme color palette and chart grayscale
- Fixed payment method potentially submitting twice on save

## [1.8.0] - Mar-19 2026
- Added Graphite (grayscale) appearance theme
- Improved split-bill group join flow: now uses invite codes for better privacy
- Fixed settlement amount display for zero-decimal currencies such as TWD and JPY

## [1.7.1] - Mar-17 2026
- Improved split billing: added member management, repayment records, and expense editing
- Improved navigation: added desktop sidebar and mobile bottom nav bar, integrated settings / changelog entry points

## [1.7.0] - Mar-11 2026
- Fixed Google avatar failing to show default initials when image fails to load
- Added split billing feature: create groups, add expenses, invite members, and view settlements

## [1.6.0] - Mar-11 2026
- Added theme switching, available in settings

## [1.5.0] - Mar-11 2026
- Improved check-in reminder email delivery reliability
- Improved settings panel: consolidated option management, check-in reminders, and subscription management into a single modal

## [1.4.1] - Mar-10 2026
- Fixed incorrect balance display in credit card balance management

## [1.4.0] - Mar-10 2026
- Fixed overlap between avatar and more-options menu when both are open
- Improved new user check-in badge display
- Fixed email line-break issue in desktop avatar dropdown
- Fixed accidental tap on empty area left of desktop "More Options" button
- Fixed garbled characters in check-in reminder email and prevented duplicate reminders on the same day
- Fixed login failure to show a friendly error message
- Added subscription management: create, edit, and disable subscriptions with automatic transaction generation

## [1.3.1] - Mar-10 2026
- Fixed check-in reminder potentially sending duplicate emails at certain times
- Improved reminder time picker to use a scroll-wheel interface
- Fixed login page getting stuck on loading when network is unavailable

## [1.3.0] - Mar-09 2026
- Added check-in reminder: users can set timezone and reminder time; system sends daily email to users who haven't checked in
- Added check-in reminder entry to menus (available on both desktop and mobile)

## [1.2.3] - Mar-09 2026
- Fixed illustrations not showing next to check-in calendar and dashboard stat cards

## [1.2.2] - Mar-01 2026
- Fixed streak-broken scolding popup not showing, and popup day count not updating after check-in

## [1.2.1] - Feb-28 2026
- Improved mobile transaction list swipe UX (4-column layout, swipe left to delete / right to edit)
- Fixed mobile avatar menu accessibility
- Added GitHub Pages auto-deployment
- Improved transaction table column display

## [1.2.0] - Feb-27 2026
- Rebuilt frontend for improved performance and maintainability
- Improved deployment stability

## [1.1.4] - Feb-25 2026
- Fixed multiple broken paths and streak day count display after refactor

## [1.1.3] - Feb-25 2026
- Fixed income and expense category label display issues

## [1.1.2] - Feb-24 2026
- Happy birthday to me 🥳
- Improved mobile filter UX

## [1.1.1] - Feb-23 2026
- Added user avatars
- Fixed option editing bug

## [1.1.0] - Feb-23 2026
- Added Changelog, accessible from the more-options menu
- Improved filter functionality
- Improved overall display experience

## [1.0.0] - Jan-15 2026
- Initial release
- Transaction tracking: income and expense entries with date, category, payment method, and notes
- Category and account management: custom expense/income categories, account types (including credit card settings)
- Daily check-in: check in on days with no spending to maintain streak
- Check-in calendar: visual display of tracking status and streak count
- Chart analysis: category pie chart and payment method breakdown
- Multi-currency support: automatic exchange rate updates (daily at 2:00 AM Taiwan time)
- Transaction filters: filter by category and payment method
- Mobile optimization: responsive layout, streak pinned to top, swipeable table
