# michaelmasonii.com

Static site for Michael Mason, deployed on Vercel from this repo. Every push to
`main` deploys to production.

## Structure

```
index.html      Temporary redirect to /gps (replace when the homepage is built)
gps/index.html  GPS lead magnet — Chapter One, email-gated. Do not modify.
vercel.json     Clean URLs + the / -> /gps redirect
```

## Routes

| URL                        | File              |
| -------------------------- | ----------------- |
| `michaelmasonii.com/`      | redirects to /gps |
| `michaelmasonii.com/gps`   | `gps/index.html`  |

## Adding a page later

Create a folder with an `index.html` inside it — the folder name becomes the
URL. `fitness/index.html` serves at `michaelmasonii.com/fitness`.

## When the real homepage is ready

1. Replace the root `index.html` with the homepage.
2. Delete the `redirects` block from `vercel.json`, otherwise `/` keeps
   redirecting to `/gps`.

## Email capture

Signups on the GPS page post to Kit form `10294094`
(`michael-mason-ii.kit.com`). The form ID lives in `KIT_GPS_FORM_ID` near the
top of the script block in `gps/index.html`.
