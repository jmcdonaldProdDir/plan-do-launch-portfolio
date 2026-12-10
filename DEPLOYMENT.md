# GitHub and Cloudflare deployment
This archive is a complete static website with index.html at its root. Extract it and copy the contents into your existing repository working directory, preserving .git and host configuration. Do not commit the ZIP as the website.

If Cloudflare Pages is already connected to that repository/branch, a push can deploy automatically. Confirm the Pages build output directory points to the directory containing index.html. For this buildless site no build command is required, unless your current project deliberately uses a build step. If it points to a subdirectory, place these files there or retain that project layout. Do not overwrite a newer site checkout blindly: this update was based on your supplied archive.

Review git status/diff first, commit the changed and removed files, then push through your existing workflow. Check the Cloudflare preview deployment before promoting to production where your workflow allows. If committing directly to your production branch, expect that it may publish immediately.

Verify the home page, one article, contact booking link, portrait, mobile navigation, privacy-policy.html, terms-of-use.html and redirects. _redirects is supported by Cloudflare Pages; Workers hosting requires equivalent routing configuration. Redirect HTML fallbacks are included for retired .html URLs.

Analytics uses the measurement ID already present in the supplied source: G-3FSJBK5R5W. Compare with the current live configuration before release. Confirmed bookings are not instrumented. Terms and Privacy substantive content was retained; vendor wording may need separate review if practices change.

Old assessment sources and scripts are not included in the publish ZIP. Assessment .html routes now provide redirects to Contact. The duplicate blog listing redirects to the canonical Insights listing. Insight article URLs remain; obsolete promotional blocks were removed and four-control terminology updated.

No GitHub push or Cloudflare deployment has been performed. Automated parsing and local link checks passed. Browser rendering and actual booking completion remain manual pre-release checks.
