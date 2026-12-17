# "Secured by Razorpay" branding audit: razorpay.com/demo checkout

Captured 17 Dec 2026 from the live demo (https://razorpay.com/demo/, Standard Checkout, ₹1). Desktop is 1440×900; mobile is an emulated iPhone 13 (390×844 @2x).

## Where the branding lives

| # | Placement | Platform | Shows on |
|---|---|---|---|
| 1 | **Left-panel footer** "Secured by Razorpay" (under the merchant illustration) | Desktop | Every checkout screen once the modal is open, including contact, methods, forms, transitions and failure/retry. It stays visible, dimmed, behind every overlay. |
| 2 | **Page footer** "Secured by Razorpay • Account & Terms" at the bottom of the scrolling content, above the sticky Continue bar | Mobile | Contact screen, payment-options home, every method view (UPI, Cards, Netbanking, Wallet, Pay Later), retry → show all options. On long screens it's below the fold until you scroll. |
| 3 | **Modal / sheet footer** "Secured by Razorpay" (centred, small) | Desktop + mobile | Netbanking "Complete your payment" dialog (desktop only), its QR-failed state, and the **"Payment could not be completed" retry screen** (card declined, payment cancelled, wallet/netbanking closed). On desktop it's at the bottom of the retry modal's scroll area. |

Related Razorpay mentions that aren't the "Secured by" badge (worth deciding on for white-labelling):
- "By proceeding, I agree to **Razorpay's** Privacy Notice • Edit Preferences" (contact screen and desktop methods footer)
- "By completing your order, you will agree with **Razorpay's** terms and conditions" (mobile card form)
- Account & Terms menu → "**Razorpay** T&Cs"; consent dialog text "…consent to Razorpay processing your data"
- The merchant logo placeholder is the Razorpay mark, but that's the demo merchant's logo, not checkout branding.

## Screens with the branding visible

| Platform | Flow | Screen | Branding visible | Screenshot |
|---|---|---|---|---|
| dweb | Login / contact | Contact details (mobile number) | Left panel footer "Secured by Razorpay" (dimmed behind modal) | [dweb/01-contact-details.png](dweb/01-contact-details.png) |
| dweb | Login / contact | Contact details – invalid number error | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/02-contact-invalid.png](dweb/02-contact-invalid.png) |
| dweb | Exit | "Are you sure you want to exit?" | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/03-exit-confirm.png](dweb/03-exit-confirm.png) |
| dweb | Home | Payment options home (UPI QR default) | Left panel footer "Secured by Razorpay" | [dweb/04-payment-options-upi-qr.png](dweb/04-payment-options-upi-qr.png) |
| dweb | Login / contact | Edit contact details | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/05-edit-contact.png](dweb/05-edit-contact.png) |
| dweb | Offers | "Save more" offers list | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/06-offers.png](dweb/06-offers.png) |
| dweb | Settings | Account & Terms menu (⋯) | Left panel footer "Secured by Razorpay" | [dweb/07-account-terms-menu.png](dweb/07-account-terms-menu.png) |
| dweb | Settings | Language picker | Left panel footer "Secured by Razorpay" | [dweb/08-language.png](dweb/08-language.png) |
| dweb | Settings | Customise your experience (consent) | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/09-edit-preferences.png](dweb/09-edit-preferences.png) |
| dweb | UPI | UPI method | Left panel footer "Secured by Razorpay" | [dweb/10-upi.png](dweb/10-upi.png) |
| dweb | Cards | Add new card form | Left panel footer "Secured by Razorpay" | [dweb/11-card-form.png](dweb/11-card-form.png) |
| dweb | Cards | Card form – invalid number error | Left panel footer "Secured by Razorpay" | [dweb/12-card-invalid.png](dweb/12-card-invalid.png) |
| dweb | Cards | Card form filled (international: name + email) | Left panel footer "Secured by Razorpay" | [dweb/13-card-filled.png](dweb/13-card-filled.png) |
| dweb | Cards | "Save your card for future payments?" | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/14-save-card-prompt.png](dweb/14-save-card-prompt.png) |
| dweb | Failure / retry | Payment could not be completed (declined) + retry options | Left panel footer "Secured by Razorpay" | [dweb/15-card-declined-retry.png](dweb/15-card-declined-retry.png) |
| dweb | Failure / retry | Same, scrolled to bottom of retry modal | Left panel footer "Secured by Razorpay" + Modal footer "Secured by Razorpay" | [dweb/16-card-declined-retry-bottom.png](dweb/16-card-declined-retry-bottom.png) |
| dweb | Netbanking | Netbanking bank list | Left panel footer "Secured by Razorpay" | [dweb/17-netbanking-list.png](dweb/17-netbanking-list.png) |
| dweb | Netbanking | "Complete your payment" (Pay via QR / bank website) | Left panel footer "Secured by Razorpay" + Modal footer "Secured by Razorpay" | [dweb/18-nb-complete-payment.png](dweb/18-nb-complete-payment.png) |
| dweb | Failure / retry | Netbanking QR – "Failed to generate QR" / Try again | Left panel footer "Secured by Razorpay" + Modal footer "Secured by Razorpay" | [dweb/19-nb-qr-failed.png](dweb/19-nb-qr-failed.png) |
| dweb | Transition | "Processing your payment" (transition) | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/20-processing.png](dweb/20-processing.png) |
| dweb | Transition | "Cancel Payment" – are you sure? | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/21-cancel-payment-confirm.png](dweb/21-cancel-payment-confirm.png) |
| dweb | Failure / retry | Payment could not be completed + retry (QR, methods) | Left panel footer "Secured by Razorpay" | [dweb/22-payment-failed-retry.png](dweb/22-payment-failed-retry.png) |
| dweb | Failure / retry | Same, scrolled to bottom of retry modal | Left panel footer "Secured by Razorpay" + Modal footer "Secured by Razorpay" | [dweb/23-payment-failed-retry-bottom.png](dweb/23-payment-failed-retry-bottom.png) |
| dweb | Failure / retry | Payment cancelled + retry, bottom of modal | Left panel footer "Secured by Razorpay" + Modal footer "Secured by Razorpay" | [dweb/24-payment-cancelled-retry-bottom.png](dweb/24-payment-cancelled-retry-bottom.png) |
| dweb | Failure / retry | Retry → Show all options | Left panel footer "Secured by Razorpay" | [dweb/25-retry-show-all-options.png](dweb/25-retry-show-all-options.png) |
| dweb | Wallet | Wallet list | Left panel footer "Secured by Razorpay" | [dweb/26-wallet-list.png](dweb/26-wallet-list.png) |
| dweb | Transition | Wallet processing (popup opened) | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/27-wallet-processing.png](dweb/27-wallet-processing.png) |
| dweb | Pay Later | Pay Later list | Left panel footer "Secured by Razorpay" | [dweb/28-paylater.png](dweb/28-paylater.png) |
| dweb | Exit | Exit confirmation (after contact) | Left panel footer "Secured by Razorpay" (dimmed) | [dweb/29-exit-confirm-after-contact.png](dweb/29-exit-confirm-after-contact.png) |
| mweb | Login / contact | Contact details (mobile number) | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/01-contact-details.png](mweb/01-contact-details.png) |
| mweb | Login / contact | Contact details – invalid number error | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/02-contact-invalid.png](mweb/02-contact-invalid.png) |
| mweb | Home | Payment options home (top, branding below fold) | below fold – see next | [mweb/03-payment-options-top.png](mweb/03-payment-options-top.png) |
| mweb | Home | Payment options home (scrolled to bottom) | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/04-payment-options-bottom.png](mweb/04-payment-options-bottom.png) |
| mweb | UPI | UPI apps & UPI ID (bottom) | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/05-upi-apps-and-id.png](mweb/05-upi-apps-and-id.png) |
| mweb | UPI | UPI ID – invalid error | below fold | [mweb/06-upi-id-invalid.png](mweb/06-upi-id-invalid.png) |
| mweb | UPI | UPI ID invalid (bottom) | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/07-upi-id-invalid-bottom.png](mweb/07-upi-id-invalid-bottom.png) |
| mweb | Cards | Add new card form | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/08-card-form.png](mweb/08-card-form.png) |
| mweb | Cards | Card form – invalid number error | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/09-card-invalid.png](mweb/09-card-invalid.png) |
| mweb | Cards | Card form filled | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/10-card-filled.png](mweb/10-card-filled.png) |
| mweb | Netbanking | Netbanking expanded (SBI, HDFC…) | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/11-netbanking-list.png](mweb/11-netbanking-list.png) |
| mweb | Pay Later | Pay Later expanded | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/12-paylater.png](mweb/12-paylater.png) |
| mweb | Wallet | Wallet expanded | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/13-wallet-list.png](mweb/13-wallet-list.png) |
| mweb | Failure / retry | Payment could not be completed + retry sheet | Sheet footer "Secured by Razorpay" | [mweb/14-payment-failed-retry.png](mweb/14-payment-failed-retry.png) |
| mweb | Failure / retry | Retry → Show all options | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/15-retry-show-all-options.png](mweb/15-retry-show-all-options.png) |
| mweb | Exit | Back to payment after exit prompt | Page footer "Secured by Razorpay • Account & Terms" (bottom of scroll) | [mweb/16-back-to-payment.png](mweb/16-back-to-payment.png) |

## Mobile screens with no branding visible

Mobile bottom sheets cover the page footer and have no badge of their own (the failure/retry sheet is the exception). They're in `mweb-no-branding/` for completeness:

- Exit confirmation sheet: [mweb-no-branding/n01-exit-confirm.png](mweb-no-branding/n01-exit-confirm.png)
- Save card prompt sheet: [mweb-no-branding/n02-save-card-prompt.png](mweb-no-branding/n02-save-card-prompt.png)
- Complete your payment sheet: [mweb-no-branding/n03-nb-complete-payment.png](mweb-no-branding/n03-nb-complete-payment.png)
- Processing your payment sheet: [mweb-no-branding/n04-processing.png](mweb-no-branding/n04-processing.png)
- Cancel payment sheet: [mweb-no-branding/n05-cancel-payment-confirm.png](mweb-no-branding/n05-cancel-payment-confirm.png)
- Offers sheet: [mweb-no-branding/n06-offers.png](mweb-no-branding/n06-offers.png)
- Account & Terms sheet: [mweb-no-branding/n07-account-terms-menu.png](mweb-no-branding/n07-account-terms-menu.png)
- Account sheet: [mweb-no-branding/n08-account.png](mweb-no-branding/n08-account.png)
- Language sheet: [mweb-no-branding/n09-language.png](mweb-no-branding/n09-language.png)
- Account & Terms from footer link: [mweb-no-branding/n10-preferences.png](mweb-no-branding/n10-preferences.png)

The merchant demo page itself has no checkout badge: `not-branded/merchant-page-after-exit.png`.

## Not covered

- **Bank / wallet / 3DS pages** open in a popup on the bank's or wallet's own domain (e.g. merchant.sbi.bank.in, amazon.in). They aren't Razorpay checkout UI and were blocked in this environment.
- **OTP / saved-cards login:** the number used is not a Razorpay-saved user, so no OTP screen appeared.
- **UPI intent / "Pay via bank's mobile app":** these hand off to a native app, which an emulated browser can't do.
- **UPI collect (entering a real UPI ID):** only the validation state was captured, so no collect request was sent to anyone.
- Retry screens show "Too many requests" as the reason in some shots because Razorpay rate-limited the repeated test attempts. The layout is the same as for other failure reasons.
