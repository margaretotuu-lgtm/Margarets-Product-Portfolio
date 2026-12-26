Case Study 03: Mobile Conversion Teardown — Vidlify


1. Context

Vidlify is an early-stage file-sharing tool allowing anonymous uploads (up to 200 MB, auto-deleted after 5 days) alongside free username-only accounts (30 GB storage, up to 5 GB per file, no email required). The founder noted that visitors were browsing the landing flow and leaving without creating an account.

2. Mobile Audit & Friction Points

Walking through the mobile experience revealed three conversion blockers:
• Heavy copy above the primary action: On the anonymous upload page, a full "What stays on our server" table pushed the upload dropzone down the mobile viewport, forcing visitors to read privacy details before testing the product.
• Strongest value proposition buried: The jump from 200 MB / 5-day expiry to 30 GB / 5 GB permanent storage—with no email required—sat in small muted text underneath the dropzone instead of appearing right after a user generated a share link.
• Copy contradiction on account claiming: While the product had recently added the ability to claim anonymous uploads upon signing up in the same browser, the "Limits in anonymous mode" table still stated that editing or deleting later was not possible.

3. Recommended Changes

1. Move the upload dropzone directly beneath the headline on mobile and place the privacy/limits tables below the fold.
2. Trigger the sign-up prompt after the share link is generated, tied to keeping the file past the 5-day window with a username-only account.
3. Update the Limits table row to reflect claiming uploads into a free account.

4. Outcome

Shared the structured notes directly with the founder, who confirmed the outdated limits copy and shipped the fix for the next release while queuing the mobile dropzone layout adjustment.
