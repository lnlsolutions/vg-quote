# The Verified Guys — estimate request landing page

Ad landing page for Meta, Instagram and Google campaigns. One job: collect an estimate request
and hand it to the dashboard with its source attached.

- `index.html` — hero, three-step process, FAQ, and the request form
- `privacy.html`, `terms.html` — required for Meta ad approval
- Leads post to the vgLeads function (`action: create`), which the admin dashboard pulls from
- Source attribution is read from `?src=` / `utm_source` plus `utm_campaign`, `utm_content`, `placement`

Live target: quote.theverifiedguys.com (CNAME to lnlsolutions.github.io, DNS only, grey cloud).
Until that record exists the page previews at https://lnlsolutions.github.io/vg-quote/
