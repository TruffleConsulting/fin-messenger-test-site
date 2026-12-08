TEST MOCK SITE FOR FIN MESSENGER (local only)

What it is: a look-alike test site with the same page structure as a typical consulting marketing site.
It is NOT the real trufflecorp.com. Do not publish it publicly or point a real domain at it.

Run it:
  cd C:\Users\truff\Downloads\truffle-fin-test-site
  python -m http.server 8080 --bind 127.0.0.1
  Open http://localhost:8080

Install Fin Messenger:
  1. In the Fin workspace, follow the course step to get the Messenger install snippet (use the TEST workspace).
  2. Paste it into fin-messenger.js (replacing the comment). Every page loads that file.
  3. Reload the page. The chat bubble should appear on all four pages.

Retheme: edit the variables at the top of styles.css.
Pages: index.html, claude-for-salesforce.html, case-studies.html, contact.html
The contact form sends nothing anywhere.
