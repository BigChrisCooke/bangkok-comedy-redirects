# Redirects

Two static sites on Render publish the `public` folder. Neither has pages of its own: each has one redirect rule, set in the Render dashboard, that sends every address to the main site.

| Domain | Rule | Goes to |
| --- | --- | --- |
| bangkok-comedy.com | `/*` | `https://www.bangkok-comedy.com/*` |
| bangkokcomedyfringe.com | `/*` | `https://www.bangkok-comedy.com/fringe` |

Do not add an index.html to `public`. Render serves a file that exists instead of redirecting.
