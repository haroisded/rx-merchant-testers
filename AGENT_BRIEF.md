# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- When a dialog or snackbar appears, screenshot it BEFORE you dismiss it: a message you
  closed unseen is not a "nothing happened".
- After typing, close the keyboard (Back) and take a NEW screenshot before the next tap: the
  layout moves when the keyboard closes, so old positions hit the wrong field.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## The app: Rx Merchant
An offline point-of-sale app for a small shop (no account, no server: data stays on the
phone). Tabs: Register (cash register / POS), Invoices (Sales Invoices), Stock, Dashboard
(sales reports), Setup (every settings page). The UI is English only, whatever the
persona's locale: report places where that blocks the persona, not the missing language itself.

## Known behaviour: do not report
Checked by the developer after the last test run. Report only if it is worse than described.
- The selling price is "Standard Selling Rate" on the New Item **Details** tab (scroll down).
  Max Discount (%) on the Sales tab is a percentage, not a price.
- An unsaved cart is not restored after Android kills the app (by design). Saved drafts are.
- Tapping an out-of-stock item shows an "Item is unavailable" dialog (titled "Cannot save": known).
- ERPNext labels (Material Receipt, UOM, Valuation Rate, Naming Series) are by design.
- Tab rows and filter chip rows scroll sideways: swipe them before reporting text as cut off.
- Required fields are marked *; Next / Save stay disabled until they are filled.
- The "Unsaved changes" prompt counts typed fields and table rows, not a switch or dropdown alone.
- `accessibility check` lines about text fields with no name, when the field shows a visible
  label: Flutter exposes the label as hint text, which the dump does not show. Ignore them.
- The 40 dp back button of the item search is a Flutter default. Ignore it.
- After a refused negative Opening Amount the field shows 0.00; it must be retyped (known).
- The currency symbol is on the LEFT by default, also where the country writes it on the right
  (Spain "€ 9,99"). ERPNext's per-currency switch "Show Currency Symbol on Right Side"
  (Setup > Currency) moves it. By design.
- Each tab keeps its place: the Stock tab reopens the last item form; tap Stock again for the list.
  The Register tab still shows the finished sale's summary after another tab (New Order is on screen).
- The "Dashboard" tab label wraps to two lines at text size 1.3 (accepted).
- No right-to-left layout for Arabic: the app is English only.
- The number pad sheet's button reads "OK". Quantities show 3 decimals everywhere ("Total Quantity",
  Dashboard "Items Sold": 2,000 in pt-BR or tr-TR is two).
- The typing tool cannot type non-ASCII characters (İ, ş, ğ, emoji): a tool limit, not the app.
- Time Zone in Setup is the device's own zone (UTC on this emulator). By design.
- A long app bar title ends in "…" at any text size (e.g. "Sales Taxes and Charges Te…", long
  item names): Material 3. At large text sizes, invoice and Stock Entry numbers wrap (a lone last
  digit, "MAT-STE-2026-0000 / 1"), the search hint ends in "…", chart titles and the Data Import
  buttons wrap: text reflow, nothing is cut off.
- With sales on one day only, Sales Trend shows a single dot.
- The receipt preview may show a spinner for a few seconds (this emulator has no GPU). Before
  reporting a double tap, count the invoices in the Invoices tab.
- ERPNext behaviour, kept: the empty Tax list shows two Add buttons; Abbreviation and Item Name
  are filled from the Store name / Item Code; labels such as "Fraction Units", "Disable In Words";
  toggle labels in mixed case ("Hide images" / "Hide unavailable Items"); the tax "Try it" preview
  without a currency symbol. Dropdown arrows with no name in the accessibility check: Flutter default.
- A field's error message can wrap to up to 3 lines.
- The item form's selling price chip row scrolls sideways (swipe it before reporting a cut chip).
- The System Settings preview shows 3 decimals (Float Precision) and 2 (Currency Precision): ERPNext.
- After Save, the item form stays open with a short "Saved" snackbar (ERPNext). Once an item has
  stock, its unit of measure is read-only; the reason is shown under the field.
- The Paid Amount row sits close to Complete Order: cosmetic, nothing is cut off.
- A chart axis may end exactly on a round maximum (200 -> 0..200); it is labelled. Axis steps are
  never below 1, so small money charts step by 1 (e.g. 0..2 for 1,50).
- Average Sale = grand total of sales (returns not subtracted) / number of sales, so it can be
  above Net Sales after a return (ERPNext-style, by design).
- A full return on the SAME day nets that day to zero, so no negative bar appears.
- The first screenshot after a screen change can be blank or a spinner (debug build, no GPU):
  take another before reporting.
- The bottom tab bar's touch targets are the Material NavigationBar default.
- On hi-IN the keyboard/typing tool may type Hindi or partial text: a tool limit, not the app.
- TABLET checkout: the payment column is capped at 560 dp and sits left in the wide pane (by design).
- Data Import's file format is fixed (dot decimals, YYYY-MM-DD dates), whatever the store's formats.
- A blank optional number field counts as 0 (ERPNext). In POS dialogs (opening, closing, refund)
  a blank amount applies 0 while you retype it.
- The printed receipt has no Total Quantity line; the invoice screen has it.
- A selected cart line's amount takes the selection colour, like its name.
- The Item Group tree is under **Stock** (Stock > Item Group), not Setup.
- The Welcome Language step lists English only (the app is English only).
- Row sheets (Stock Entry > Add Row, an item's extra unit, report filters): Back or a tap outside
  closes the sheet and drops the unfinished row, with no "Unsaved changes" prompt (by design).
  While a sheet is open it covers the tab bar, so tabs cannot be tapped (by design).
  In EVERY row sheet Done is enabled once the row's pickers (Item, unit) are chosen, also while a
  typed field (Qty, Conversion Factor, Barcode, Description, Attribute Value) is blank or wrong:
  like Save, it checks the typed fields when tapped and refuses with a "Cannot save" dialog.
- Submitting a return ends on the Register-style summary (Print Receipt, New Order) while the
  Invoices tab stays selected (ERPNext POS, by design).
- Report tables (Dashboard, Stock reports) scroll sideways: at large text the amounts can be off
  screen until you swipe the table. The Total row is pinned at the bottom of the table.
- The checkout refusal box takes at most a third of the screen and scrolls inside itself when longer.
- At text size 2.0 a Payment Modes chart label can end in "…"; its table shows the full name.
- The number pad has no clear key (digits, point, backspace: ERPNext's pad).
- Amount in words uses the singular ("Cent", "Centavo"): ERPNext's money_in_words.
- A new Stock Entry row's Qty starts at 1.000 (ERPNext default).
- Setup > Naming Series > Update Series: "Prefix" is the dropdown's label; Current Value fills
  once a prefix is chosen.
- The "DEBUG" ribbon in the top-right corner comes from the debug build.
- Report filter sheets have no Apply button: each filter applies as soon as it changes (ERPNext);
  typed filters (Voucher #, Serial No) apply as you type, and part of a number matches. They have no
  clear (X) button: delete the text. Back closes the sheet. A sheet's last field can sit flush with
  the bottom edge: the sheet scrolls.
- Back on a form with typed changes asks "Unsaved changes", also when the keyboard is already closed.
- "Credit Note Issued" is the status of a sale with at least one submitted return, partial or full
  (ERPNext).
- Sales Analytics and Gross Profit group by item, so they list no invoice numbers; Item-wise Sales
  lists them.
- The date picker keeps English month and day names (header "Tue, Dec 1"); only the typed date format and the first
  weekday follow Setup > System Settings. The week starts on Monday by default for every country
  (System Settings > First Day of the Week changes it).
- The time picker (Posting Time) follows the device's 12/24-hour setting (known).
- A Stock Reconciliation row allows Qty 0 (counted as none in stock); a negative count shows
  "Quantity must be above zero.".
- Dropdown menus scroll: an option can sit below the menu's fold (System Settings > First Day of the
  Week: scroll the menu to reach Sunday).
- The wizard's first item has no price or stock: its Register tile shows 0,00 / 0,000 until you give
  it a selling price and stock.
- Item-wise Sales' first filter is the Item picker: while empty its label "Item" sits inside the box
  (it is not an unlabelled dropdown). Group By exists on Gross Profit only.
- While the keyboard is open, a tap may only close the keyboard: close it with Back first (Rules),
  then judge the button.
- The "Cannot save" dialog ("Some fields need attention…") covers the message under the field:
  read that message after OK (same dialog as Save). From then on the form checks its fields as you
  type: a message goes away as soon as the field is right.
- Gross Profit's Item column shows the item code, not its name (ERPNext's report).
- An open dropdown menu covers the fields below it and its own label (Material menu).
- Switches in Global Defaults, POS Settings and other settings pages have no help text (ERPNext
  labels).
- A submitted Stock Entry shows "Edit Posting Date and Time" switched on and greyed (its posting
  time is fixed once submitted).
- Dashboard > Top Items: on a narrow phone at text 1.15 the Value / Quantity toggle sits under the
  title for both choices; it is a fault only if it moves when tapped.
- A typed date that is in the wrong format and one that does not exist (31 February) get the same
  short message, "Invalid date." (the field's hint shows the format). In the date RANGE dialog at
  text 2.0 it may end in "…", and the narrow date fields may scroll the first digit out of view
  ("2/31/2026" for 02/31/2026).
- Flutter's date range picker: the error shows under the Start AND the End Date, and only after OK;
  on the tablet the large "Date Range" heading wraps; calendar day cells are about 42 dp. In typing
  mode it shows two headings ("Select range" and "Date Range"); on the tablet the calendar is a
  narrow column in a full-screen dialog.
- Number of Backups is set in Setup > System Settings; Setup > Backups shows it as a row that opens
  System Settings (ERPNext).
- A report with no matching rows shows "No entries for these filters" in the middle of the page,
  which an open filter sheet covers: close the sheet before reporting a blank page. A typed filter
  also narrows the rows behind the open sheet: close the sheet to see them.
- Back on a tab's first screen (e.g. the Dashboard) leaves the app (Android).
- Read-only settings fields are greyed, with a line under each saying why: Global Defaults Default
  Currency "Set on Store Profile." until a document is submitted, then "Locked: documents have been
  submitted in this currency."; System Settings Time Zone "From the device's settings.". After a
  submit, System Settings Currency Precision is locked with the same note (ERPNext). Adding an item
  with Opening Stock submits a Stock Entry, so it locks these too.
- Welcome wizard on a small phone with the keyboard up: the form scrolls between the title and
  Back / Next; a field below the fold (Abbreviation) is reached by scrolling.
- Cart line sheet (tap a line in the cart): Discount (%) and Discount Amount sit one above the other
  on a phone and on a tablet side sheet narrower than 600 dp; side by side on a wide tablet pane.
  Both are greyed until Setup > POS Settings > "Allow User to Edit Discount" is switched on and
  saved (off by default, ERPNext); the Rate field likewise needs "Allow User to Edit Rate".
- Known open bugs, already logged, do not report them: (P-19) Global Defaults may name the US
  Dollar "Dolar estadounidense"; (P-20) on a TABLET at text 2.0 the Register's number pad mode
  buttons wrap mid-word ("Quantit y", "Discou nt (%)").

## Regression checks (fixed since the last run: confirm each one, with a screenshot)
- A DASHBOARD report left open in its tab updates by itself (this broke in the last run): open
  Dashboard > Item-wise Sales (or Gross Profit, or Sales Analytics: tap the Items Sold card), choose
  a filter if you like, and leave it open; tap the Register tab and make a sale; tap the Dashboard
  tab: the report already shows the new sale in its rows and totals, WITHOUT closing and reopening
  it, and your filters stay. The same after a return made in the Invoices tab (Item-wise Sales lists
  the ACC-SINV-RET-… row; Gross Profit's quantity drops). Same for Stock > Stock Balance and Quick
  Stock Balance left open, then a sale: the quantity drops without reopening.
- A Setup page left open locks by itself: on a store with NO stock yet (adding an item with Opening
  Stock submits a Stock Entry, which locks at once), open Setup > Global Defaults: Default Currency
  is greyed with "Set on Store Profile." under it. Leave the page open, tap the Register tab and Open
  the POS session (or make a sale, or submit a Stock Entry), then tap the Setup tab: the same page now
  shows "Locked: documents have been submitted in this currency." WITHOUT reopening it. The same for
  Setup > Store Profile (Default Currency) and Setup > System Settings (Currency Precision).
- Read-only fields say why: Setup > System Settings > Time Zone is greyed with "From the device's
  settings." under it; Global Defaults Default Currency before any submitted document: "Set on
  Store Profile.".
- Cart line sheet: put an item in the cart and tap its line. On a PHONE Discount (%) and Discount
  Amount are one above the other, and at text 1.3 / 2.0 the label "Discount Amount" is whole (NOT
  "Discount Amo…"). On the TABLET's wide item pane they are side by side, both labels whole. With
  Setup > POS Settings > "Allow User to Edit Discount" switched on, a discount typed there changes
  the line and the grand total correctly.
- Earlier fixes held in earlier runs; report only if BROKEN: a typed impossible date says "Invalid
  date." on ONE line with no "BOTTOM OVERFLOWED" stripe, keyboard open, at 1.15 and 2.0 (Invoices
  Date range, Dashboard Custom, a report filter's From Date); Stock Ledger left open in the Stock tab
  shows a later sale; a SUBMITTED Stock Entry / Reconciliation shows its number in the app bar at
  2.0 ("…" fine, empty not) with the "Submitted" chip at the top of the form; after a refused Done /
  Save the message under the field goes away as you type (Additional Cost Description, extra unit
  Conversion Factor, Item Attribute Value, Max Discount 500 -> 50); Global Defaults after a sale:
  Default Currency greyed with the lock note; Stock Ledger Voucher # (from a
  submitted Stock Entry's Stock Ledger icon only that entry shows; deleting the text, no Enter,
  shows every entry, sales too; part of a number narrows the list as you type; reopened Filters show
  what is applied); row sheet Done ENABLED with "Cannot save" in the extra unit (blank / 0), Barcode
  (EAN "123", blank), Additional Cost (blank Description) and Item Attribute (blank value) sheets;
  range pickers take a typed date in the store's Date Format and start the week on the First Day of
  the Week; Setup > Backups "Number of Backups" row opens System Settings; Top Items toggle not flush
  with the card edge at 1.15; Stock Entry / Reconciliation row Done
  enabled, a bad Qty (0, -5, abc-5) gives "Cannot save", sheet kept, no row; no "Qty as per Stock
  UOM" line under a refused Qty; Top Items toggle icons + check mark, keeps its width and place, chart
  still; chart axis end labels ("10") inside the chart at 2.0; Data Import gap between the notes;
  a tall PHONE filter sheet (Stock Ledger) scrolls to every field; odd typed report filter dates
  refused without a crash; PHONE report filter sheet fields full
  width, the sheet scrolls to every field; report tables reach the right edge (phone and tablet);
  Stock Entry Purpose dropdown, "Material Receipt" on one line at 1.3 / 2.0; row Qty 0 / -5 / abc-5
  refused under the field, Reconciliation -1 refused and 0 allowed; typed dates in the store's Date
  Format, first weekday follows System Settings; Max Discount 500 saved from Details opens the Sales
  tab; POS Opening "Leave 0 if the drawer starts empty."; Data Import notes one size; Top Items check
  mark; Item-wise Sales invoice numbers whole on
  one line, rows hold two lines at 2.0; checkout refusal with its icon right above Complete Order at
  2.0; PHONE row sheet covers the tab bar with Done on screen; TABLET invoice Items table spans the
  pane; Global Defaults "code · name"; currency symbol on the same line as its amount; Data Import
  "YYYY-MM-DD" on one line; Naming Series help; invoice detail "Total Quantity" above
  the totals; line amounts at body size on every list; a cleared Max Discount saves as 0; a blank
  Item Price Rate, Stock Entry Qty or Conversion Factor says "This field is mandatory."; error icon
  on the checkout refusal; Store Profile "code · name"; Data Import "In the file, …"; Top Items
  Quantity axis "0 1" (no repeated label); Cash pre-filled + card covering the total -> Complete
  Order disabled, Cash 0 completes, card alone for the exact total completes, Cash above the total
  gives change; TABLET split view has ONE Back arrow; Total Quantity in the cart, order summary
  and return form; Setup list keeps its place after Back; POS Opening card scrolls with the page;
  chart axes end on a labelled round number, dates not clipped at 2.0; Opening Stock -5 error under
  the field; keyboard stays closed after "Cannot save"; "1.234" says use ","; radio icon on the
  selected payment mode; "BR" search lists BRL first; pad sheet with every key and OK; Complete
  Order, Print Receipt, New Order on screen; decimal key mark; number and date formats per country
  (Russia 1 234 567,89 dd.mm.yyyy, Japan yyyy-mm-dd, US mm/dd/yyyy, Spain/Brazil 1.234,56
  dd/mm/yyyy); Max Discount 500 error under the field; currency names after the dot; stock list at
  2.0; opening labels; "Unsaved changes" on Back; bad numbers refused (abc-5, 1e12, zero Valuation
  Rate); Opening Amount -50 refused; "Add your first item" opens New Item; E£, ₽, R$; Gross Profit
  below 100%.

## What to check
1. First launch: the Welcome wizard until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Money is right: line totals, taxes, discounts and grand total in the Register and on
   invoices; stock quantity drops after a sale; the Dashboard matches the sales you made.
4. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast, wide tables on small phones.
5. Error and empty states: empty lists, mandatory fields, letters in number fields,
   negative or huge quantities and prices.
Out of scope: real barcode scans (camera) and Bluetooth thermal printing. Opening the
scanner or printer screen and denying the permission is in scope: the app must not crash.
6. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - Regression checks you reached: one line each, "holds" or "BROKEN", with the screenshot.
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
