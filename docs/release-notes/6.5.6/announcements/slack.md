Hello @channel! :wave:

Webiny 6.5.6 is out, just in time for the holidays! :christmas_tree: :rocket:

The main fix is for content reviews. Before, an entry with invalid data (for example, an empty required field) could be sent for review. Once approved, it got stuck: it couldn't be edited, published, or copied into a new revision. Requesting a review now validates the entry first. If you already have a stuck entry, "New Revision" now works on it, and the button sits in the top bar so it's easy to find.

Opening an entry or a page with workflows enabled is also faster. The review bar shows up about 0.7 seconds sooner.

Lambda functions now run on Node.js 26 (up from 24). This applies the next time you deploy. If you have custom Lambda code, make sure it runs on Node 26.

Check out the changelog to learn more.

—

As usual, the release notes can be found on the following links:point_down::skin-tone-2::
Changelog: https://www.webiny.com/docs/release-notes/6.5.6/changelog
How To Upgrade: https://www.webiny.com/docs/release-notes/6.5.6/upgrade-guide

—

That's the last release of the year from us. Thank you for building with Webiny in 2026! Merry Christmas and happy holidays from the whole Webiny team, and see you in the new year! :santa: :gift: :snowflake:
