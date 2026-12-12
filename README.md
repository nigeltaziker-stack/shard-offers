# Shard Riverside Offers

The public special offers page for The Shard Riverside Inn, linked from posters and QR codes. One static page, no database.

This repo is **public**: never put keys, prices still under discussion or anything private in it. Keep the page in the house style (Shard Riverside brand kit: river `#1A5A78`, paper `#FBF8F2`, Cormorant Garamond and Source Serif 4, "Est. 1766").


## At a glance

| | |
|---|---|
| Business | The Shard Riverside Inn |
| Live | https://shard-offers.netlify.app (gift voucher maker for managers: `/voucher/`, not linked from the offers page) |
| Code | https://github.com/nigeltaziker-stack/shard-offers (this repo is the master copy) |
| Database | Supabase: none (static page). Gift vouchers are logged with Netlify Forms (form `gift-voucher-log`) |
| Hosting | Netlify, builds on every push to `main` |
| Deploy | Edit `index.html` → push to `main`. |
| Register | [App Register](https://claude.ai/artifact/6pqSygechuWbGeeRjKaj9D) |

**Rules:** GitHub is the only master copy; don't edit copies in SharePoint/OneDrive. Database changes go in before the code that needs them. Keys and passwords live in Netlify/Supabase settings and 1Password, never in the repo. When you change this app, update its card in the App Register.
