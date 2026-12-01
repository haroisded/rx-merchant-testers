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
- The "Dashboard" tab label wraps to two lines at text size 1.3 (accepted).
- No right-to-left layout for Arabic: the app is English only.
- The number pad sheet's button reads "OK". "Total Quantity" shows decimals (e.g. 2,000).
- The typing tool cannot type non-ASCII characters (İ, ş, ğ, emoji): a tool limit, not the app.
- Time Zone in Setup is the device's own zone (UTC on this emulator). By design.
- A long app bar title ends in "…" at any text size (e.g. "Sales Taxes and Charges Te…", long
  item names): Material 3. At large text sizes, invoice numbers wrap, the search hint ends in "…",
  chart titles and the Data Import buttons wrap: text reflow, nothing is cut off.
- With sales on one day only, Sales Trend shows a single dot.
- The receipt preview may show a spinner for a few seconds (this emulator has no GPU). Before
  reporting a double tap, count the invoices in the Invoices tab.
- ERPNext behaviour, kept: the empty Tax list shows two Add buttons; Abbreviation and Item Name
  are filled from the Store name / Item Code; labels such as "Fraction Units", "Disable In Words".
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

## Regression checks (fixed since the last run: confirm each one, with a screenshot)
- Dashboard > Item-wise Sales (also Sales Analytics, Gross Profit): at text size 1.0 every invoice
  number is whole on one line (e.g. ACC-SINV-2026-00001 and -00002 are told apart, no "…"). At 2.0
  each row holds its two lines: no text cut in half; swipe the table to reach the amounts.
- Checkout refusal "Change is given in cash only: …" (Cash pre-filled + the full total on Credit
  Card): the icon and the whole message sit right above Complete Order and are readable without
  scrolling the page, also at text size 2.0.
- PHONE row sheet (Stock > Stock Entry > Add Row, an item's extra unit): the sheet covers the tab
  bar, and Done (with Delete) is on screen without scrolling the fields, also on a small phone and
  at text size 2.0. Done adds the row.
- TABLET: Invoices > an invoice beside the list: the Items table spans the pane and its Amount
  column lines up with the totals below it.
- Setup > Global Defaults: Default Currency reads "code · name" (e.g. "RUB · Russian Ruble").
- An amount keeps its currency symbol on the same line (e.g. "£ 3.00" in the Invoices list at 1.3).
- Setup > Data Import notes: "YYYY-MM-DD" on one line. Setup > Naming Series: the help text
  explains ".YYYY.", ".MM." and "#####" clearly.
- Earlier fixes held in earlier runs; report only if BROKEN: invoice detail "Total Quantity" above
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
