# Self-host Yenni Games

Publish the contents of `dist/` at the root of your HTTPS site. No build command, dependencies, environment variables, or backend are required for the website. Keep the directory layout intact.

| Public URL | File |
| --- | --- |
| `https://yennigames.com/` | `dist/index.html` |
| `https://yennigames.com/privacy` | `dist/privacy/index.html` |
| `https://yennigames.com/support` | `dist/support/index.html` |

Enable directory index serving. Redirects from `/privacy` to `/privacy/` and from `/support` to `/support/` are fine. Use your hosting provider’s DNS and TLS instructions. The `.openai` folder is not part of the public website.

Preview locally from this folder with `python3 -m http.server 8765 --bind 127.0.0.1 --directory dist`.

Before App Store submission, add a monitored public support email to the support page and review the privacy policy against your actual data retention and deletion practices. Verify both HTTPS links in Yenni’s Settings after your domain is live.
