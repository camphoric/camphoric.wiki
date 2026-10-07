# Test plan: the new payments and invoices (PR #741)

Thank you for helping test! This round is on the **test site,
[dev.registration.larkcamp.org](https://dev.registration.larkcamp.org)**. Nothing there is real:
no money moves, and nobody is really registered for camp.

## What changed

- **Every payment now belongs to an invoice.** An invoice is a bill for part or all of what a
  registration owes. "Pay by check" makes an invoice that waits for the check. Paying online
  pays an invoice right away.
- **The online handling fee is charged only when you pay online,** and only on what you pay at
  that moment. If an event has no handling fee, you'll never see one.
- **You're registered as soon as you press a payment button,** even if PayPal then fails or you
  close the window. You can finish paying later.
- **Organizers can send you an invoice by email.** It includes a link to a page where you can pay
  it online, even if you first chose to pay by check.
- **Organizers can refund money,** including back through PayPal.

## Before you start

The test coordinator gives you:
- the link to the **test event's registration page**;
- a **PayPal sandbox buyer login** (a pretend PayPal account) and a **test card number**;
- for Part C, an **organizer login** on the test site, with a role of Admin, Registrar or
  Reporter.

**Never enter your real PayPal password or a real card number on the test site.** Use only the
sandbox login and test card you were given.

Use **your own email address** when you register, so you receive the emails and can check them.
Feel free to make up campers, and use a different made-up name for each test so your
registrations are easy to tell apart.

## How to report a problem

For anything that looks wrong, confusing or broken, send the coordinator:
- **the test number** (for example A4);
- **what you did and what you expected**, and **what actually happened**;
- **a screenshot**, if you can;
- **the email address and camper names you used**, plus the time.

Wording that confuses you is worth reporting too.

---

## Part A — Registering (everyone)

Tick each box when it works as described. If the event has only one payment choice, skip the
steps about choosing a deposit.

- [ ] **A1. Fill in the form.** Register one or two made-up campers.
  - **Expect:** the price on the form doesn't include a handling fee. At most, a note says what
    percent is added when paying online.
- [ ] **A2. Payment choices.** On the payment page, if there's a choice (for example, full
  payment or a deposit), switch between them.
  - **Expect:** the check button ("Pay $X by check") and the online amount change to match. The
    online amount is the check amount plus any handling fee.
- [ ] **A3. Pay by check.** Press **Pay $X by check**.
  - **Expect:** a confirmation page telling you to send a check for $X, and one confirmation
    email. The email shouldn't say you've paid.
- [ ] **A4. Pay with PayPal.** Start a new registration. Press the **PayPal** button and sign in
  with the sandbox buyer login.
  - **Expect:**
    - PayPal shows a single line, "Total for Invoice #… for {event name}", for the online
      amount.
    - After you approve, you get a confirmation page saying you've paid, and one email.
- [ ] **A5. Pay by card.** In a new registration, press **Debit or Credit Card** and use the test
  card.
  - **Expect:** the same as A4, paid by card.
- [ ] **A6. Change your mind, then try again.** In a new registration, press **PayPal**, then
  close the PayPal window without paying.
  - **Expect:** a message: "You're registered — your payment didn't go through", with the amount
    still due.
  - Press PayPal again and pay. **Expect:** it works, and you get one confirmation email (not
    two).
- [ ] **A7. Change your mind, then pay by check.** Press **PayPal**, close the window, then press
  **Pay by check**.
  - **Expect:** the confirmation asks for a check for the **check amount**, with no handling fee.
- [ ] **A8. Change your mind, then pay later.** Press **PayPal**, close the window, then press
  **Finish and pay later**.
  - **Expect:** a confirmation page and email that say the amount is still due.
- [ ] **A9. Close the tab and come back.** Press **PayPal**, then close the whole browser tab.
  Using the same browser, open the registration link again.
  - **Expect:** the form says "You've already sent this registration", with **Continue to
    payment** and **Start a new registration**. Press **Continue to payment**: you're on the
    payment page for the same registration, showing everything you entered. You don't have to
    fill in the form again.
- [ ] **A10. Close the tab and walk away.** Press **PayPal**, close the tab, and don't come back.
  - **Expect:** within about 30–60 minutes, a confirmation email arrives saying you're
    registered and the amount is still due.
- [ ] **A11. Reload after paying.** After any finished registration, reload the confirmation
  page or press the browser's Back button.
  - **Expect:** no second email. The organizers won't see a second registration.
- [ ] **A12. Read your emails.** Look over every confirmation email from Part A.
  - **Expect:** amounts are right, with no blanks, "None" or "$0.00 paid" where you paid. The
    emails make sense for what you did.

## Part B — Paying an invoice from a link (everyone)

For this part, ask an organizer tester (or the coordinator) to **send you an invoice** for one of
the registrations you paid by check in Part A.

- [ ] **B1. The invoice email.** Open the email.
  - **Expect:** it says what the invoice is for and how much is due (and when, if there's a due
    date). It has a **Pay online** link.
- [ ] **B2. The pay page.** Click **Pay online**.
  - **Expect:** a page showing:
    - the event name and the invoice number;
    - what the invoice is for and how much is due;
    - your campers as **first name and last initial** only (for example "Pat A.").

    Your email address and the organizers' notes shouldn't appear anywhere on it.
- [ ] **B3. Pay it.** Pay with the sandbox PayPal login or the test card.
  - **Expect:**
    - The amount includes the handling fee if the event charges one, since you're paying online.
    - Afterwards, the page says "Thank you — your payment is in" and shows **Paid**.
- [ ] **B4. Open the link again.**
  - **Expect:** "This invoice is paid. Thank you!", and no payment buttons.
- [ ] **B5. Change your mind on the pay page.** On another invoice link, start PayPal, then close
  the PayPal window.
  - **Expect:** nothing is charged, and you can try again.
- [ ] **B6. A broken link.** Change one letter at the end of the link and open it.
  - **Expect:** "Invoice not found".
- [ ] **B7. Forwarded link.** Open the pay link in a different browser or on your phone, where
  you've never signed in.
  - **Expect:** it works the same. No login is needed.

---

## Part C — Organizer tests (organizer login required)

Sign in at the test site's admin with the organizer login you were given, and open the test
event. Most of these need the **Registrar** or **Admin** role. Use registrations made in Part A.

### Finding registrations

- [ ] **C1. They're all listed.** Open **Registrations**.
  - **Expect:** every registration from Part A is there, including the ones where PayPal was
    closed. Status reads:
    - **Unpaid** for check registrations and abandoned PayPal;
    - **Paid** where PayPal or card went through.

    Abandoned PayPal ones also say they "chose to pay online and it didn't go through".
- [ ] **C2. The money summary.** Open a registration's fees and payments.
  - **Expect:** price, any handling fees, total owed, total paid and balance, plus how much of
    the balance isn't on an invoice yet. Below that, each invoice with its status.

### Recording payments

- [ ] **C3. Record a check.** On a check registration, choose **Record a payment**.
  - **Expect:** "Apply to" picks the open invoice and fills in the amount due. After saving, the
    invoice is **Paid**, and the registration is Paid (or **Partial** if it was a deposit).
- [ ] **C4. Two checks for one invoice.** On another check registration, record a check for less
  than is due, then a second check for the rest.
  - **Expect:** the invoice shows **Partially paid**, then **Paid**.
- [ ] **C5. A payment on its own.** Record a donation with **Apply to: On its own**.
  - **Expect:** a new "Payment received" invoice for exactly that amount.
- [ ] **C6. Too much.** Record more than an invoice asks for.
  - **Expect:** the invoice shows **Overpaid**, and the registration shows **Refund due**.

### Changing invoices

- [ ] **C7. Edit an invoice.** Change an invoice's description, amount, due date, memo (shown to
  the payer) and notes (for organizers only). Try **Use the balance** and **Calculate** (fills in
  the handling fee).
  - **Expect:** the changes save, and the totals update.
- [ ] **C8. Cancel and reopen.** Cancel an unpaid invoice (give a reason), then reopen it.
  - **Expect:** a cancelled invoice asks for nothing. Reopening brings it back.
- [ ] **C9. Can't cancel a paid invoice.** Try to cancel an invoice that has a payment on it.
  - **Expect:** it's refused, with an explanation.
- [ ] **C10. Check PayPal order.** On an abandoned PayPal registration from A9 or A10, press
  **Check PayPal order**.
  - **Expect:** it reports nothing was taken and clears the order.

### Sending invoices

- [ ] **C11. New invoice.** On a check registration, press **New invoice**.
  - **Expect:** it starts as "Registration balance", for the amount not yet on an invoice. Add a
    memo and a due date, then press **Make invoice**.
- [ ] **C12. Copy the pay link.** Press **Copy pay link** and paste it into another browser.
  - **Expect:** the pay page from B2.
- [ ] **C13. Send it.** Press **Send invoice** and confirm. Use a registration with your own
  email, or one belonging to a tester doing Part B.
  - **Expect:** the email arrives, and it appears in the event's **Email → History** as an
    "Invoice".
- [ ] **C14. After it's paid online.** After someone pays it (B3), look at the invoice.
  - **Expect:**
    - It's **Paid**, and the payment notes say "Paid online".
    - If the event has a fee, the invoice's handling fee is filled in now, even though the
      registrant first chose to pay by check.
- [ ] **C15. The invoice email itself** (Admin). On the event's **Home**, find **Invoice email**.
  Change its wording and look at the preview for a few invoices. Save it, then send an invoice.
  - **Expect:** the email sent uses your new wording.

### Refunds

- [ ] **C16. Partial refund through PayPal.** On a PayPal-paid registration, choose **Refund**,
  then **Refund through PayPal**. Enter part of the amount and a reason.
  - **Expect:** the refund appears under the payment ("Refunded $X"), and the balance goes up by
    that much.
- [ ] **C17. The rest, then too much.** Refund the rest of the same payment, then try to refund
  more.
  - **Expect:** refunding the rest works. Refunding more is refused.
- [ ] **C18. Record a refund.** On a check payment, choose **Refund**, then **Record a refund**
  (as if a check were mailed back).
  - **Expect:** it's recorded with your date and notes.
- [ ] **C19. Refund the difference.** Lower the amount of a paid invoice (for example, a meal
  plan was dropped), then press **Refund the difference**.
  - **Expect:** it's filled in with the extra that was paid. After refunding, the invoice is
    **Paid**.

### History

- [ ] **C20. Change history.** Open a registration's **History**.
  - **Expect:**
    - Changes made by the registrant online are by **"Anonymous User"**.
    - Changes you made show your name.
    - Invoice and payment changes are listed.

## Part D — Who can do what (organizer logins)

Try these with each role you have a login for. Where it says ✗, the button shouldn't be there.

| Action | Admin | Registrar | Reporter |
|---|---|---|---|
| D1. See invoices, payments and their notes | ✓ | ✓ | ✓ (can't change them) |
| D2. Record a payment or refund; edit, cancel or reopen an invoice | ✓ | ✓ | ✗ |
| D3. New invoice, Send invoice | ✓ | ✓ | ✗ |
| D4. Copy pay link | ✓ | ✓ | ✓ |
| D5. Delete a payment, or an invoice nothing was paid on | ✓ | ✗ | ✗ |
| D6. Delete a payment that has a refund | ✗ (refused, with a reason) | ✗ | ✗ |
| D7. Edit the invoice email | ✓ | ✓ | ✗ |

- [ ] **D.** Every row checked with every role you have.

## Part E — Older registrations (organizers who know the data)

The test site has a copy of real registrations, converted to invoices.

- [ ] **E1. Balances match.** Pick a handful of registrations you know, such as one paid by
  check, one by PayPal, and one with several payments. Compare each one's balance with the live
  site.
  - **Expect:** the same balance on both. Earlier payments sit on invoices: "From registration"
    for the first payment, and "Payment received" for later ones.

---

## For the coordinator (before inviting testers)

- [ ] The test site runs this PR's code.
- [ ] It sends **real email**, so testers receive confirmations and invoices.
- [ ] Its background worker is running. Queued email and the 30-minute reminder (A10) depend on
  it.
- [ ] **PayPal sandbox** credentials are set on the server and on the test event. Testers have a
  sandbox buyer login and a test card.
- [ ] The test event is **open for registration**. It has PayPal on and, ideally, a handling fee
  and a deposit choice, so A2, A7, B3 and C14 show something.
- [ ] Organizer test logins exist for **Admin**, **Registrar** and **Reporter**.
- [ ] After testing, collect reports by test number.
