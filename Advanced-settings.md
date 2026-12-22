Besides [uBO's own advanced settings](https://github.com/gorhill/uBlock/wiki/Advanced-settings), the port has nine of its own. Their names start with `uxp`. Each one turns a change on or off; with it off, uBO does that part as it would on Firefox. [What is different from uBlock Origin](https://github.com/SecondCityOsD/uBlock/wiki/What-is-different-from-uBlock-Origin) explains the changes themselves.

You don't need to touch them, unless something doesn't work: see [Troubleshooting](https://github.com/SecondCityOsD/uBlock/wiki/Troubleshooting).

## How to change one

1. Open uBO's dashboard, then its _Settings_ pane.
2. Tick "I am an advanced user", then click the gears icon beside it.
3. Find the line of the setting and change its value to `true` or `false`. Leave the other lines as they are.
4. Click "Apply changes".
5. Reload the page you are testing. For the settings marked _restart_ below, restart the browser instead.

To go back, set the value to its default again.

## The settings

| Setting | Default | When `true` | Takes effect |
| ------- | ------- | ----------- | ------------ |
| `uxpSharedGenericFilters` | `true` | Generic cosmetic filters are in style sheets shared by all pages | Next page |
| `uxpProceduralBeforePaint` | `true` | Procedural filters apply before a page is first painted | Next page |
| `uxpScriptFiltersInPage` | `true` | `##^script:has-text()` filters stop the script in the page, which doesn't have to wait | Next page |
| `uxpHideBlockedBeforePaint` | `true` | Blocked images and frames are hidden before they are painted | Restart |
| `uxpScriptletsPerPage` | `true` | Each page gets only the scriptlets which apply to it | Restart |
| `uxpFastMessages` | `true` | Messages between uBO and its script in a page don't wait behind the page's work | Restart |
| `uxpOffThreadResponses` | `true` | The browser reads pages and decodes images on their own threads | Restart |
| `uxpRequestHeadersOnDemand` | `true` | A request's headers are read only when a filter asks for them | Restart |
| `uxpRefuseBlockedLoads` | `false` | Blocked scripts and style sheets are refused before they are requested | Restart |

`uxpOffThreadResponses` needs `uxpRequestHeadersOnDemand`: with the latter off, uBO listens to every response again.
