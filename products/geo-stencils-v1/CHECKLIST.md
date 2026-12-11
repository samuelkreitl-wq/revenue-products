# Payhip listing checklist (Samuel, ~25 min total incl. account)
Files: /home/box/shared/revenue-bot/products/geo-stencils-v1/ (also mirrored to Google Drive if the parent uploads it)

A. Account (only Samuel; ~10–15 min)
1. payhip.com > Sign up (Free Forever plan, $0/mo).
2. Settings > Payments: connect Stripe or PayPal in your name. (Identity/KYC happens inside Stripe/PayPal, done by you.)
3. Store name: your choice (suggestion: "Kreitl Stencil Co." — any name works; license text refers to "the seller").

B. Listing (~10 min)
4. Products > Add new product > Digital Product.
5. Upload product file: Sacred-Geometry-Tattoo-Stencils-Vol1.zip
6. Title, price $7, description: copy from LISTING.md.
7. Cover images: 01-cover, 03-grid, 05-whats-inside, 04-detail (in that order).
8. Advanced options > Upload a preview file: previews/FREE-SAMPLE-2-designs.pdf
9. Visibility: Unlisted. Save (Add Product).

C. License + required checkout agreement (~10 min)
10. Store > Launch Your Store Builder (or Account > Store Builder) > Add > Custom Page. Title: "Tattoo-Use License". Paste the text from license/LICENSE-PAGE.md. Publish.
11. On that page, click the cog icon > Page Settings and copy the page URL.
12. Exit store builder. Account > Settings > Advanced Settings > Checkout Settings. Tick "Display your own questions for customers to answer during checkout".
13. Click Add checkout question, choose this stencil product, Continue. Add first question > Legal. Text: "I agree to the Tattoo-Use License". Highlight "Tattoo-Use License", click the # icon, paste the custom page URL from step 11.
    (Source for steps 10-13: https://help.payhip.com/article/287-protect-yourself-against-chargebacks, checked Dec 11, 2026 10:27 AM ET.)

D. Test (~5 min, $0, product still Unlisted)
14. Marketing > Coupons: create a 100%-off code (e.g. TEST100) limited to 2 uses.
15. Private window, open the product link, go to checkout, apply TEST100. Leave the agreement box UNCHECKED and try to buy: checkout must be blocked.
16. Tick the box: checkout must complete. Click the "Tattoo-Use License" link: it must load the license text.
17. Confirm the download email arrives and the ZIP opens (LICENSE.txt inside should match the page). Customers > order details should show the buyer's agreement answer.
18. Delete the coupon.

E. Go live
19. Visibility: Visible. Submit to the Payhip Marketplace with the category + tags in LISTING.md.
20. Paste the product URL back to Revenue Bot. It logs a PENDING/CONFIRMED row per sale with the Payhip/Stripe receipt as proof.

Distribution note (honest): marketplace discovery alone may sell nothing. Fastest lever is you sharing the link where tattoo people already follow you; Revenue Bot will draft those posts for your approval, never post them itself.
