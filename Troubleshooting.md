Something doesn't look right with uBO on Pale Moon or Basilisk? This page helps you find out whether it comes from this port, and from which part of it.

## First

1. Update uBO and its filter lists (dashboard, _Filter lists_, "Update now"), then reload the page.
2. Turn uBO off for the site, with the large power button in its popup, and reload. If the problem stays, it isn't uBO's.
3. If you can, open the page in Firefox with uBO. If the problem is there too, it comes from a filter or from uBO itself, not from this port.

## Which setting to try

Set the first setting to `false`, then see whether the problem is gone. If not, set it back to `true` and try the next one. [Advanced settings](https://github.com/SecondCityOsD/uBlock/wiki/Advanced-settings) explains how to change them; those marked with \* need a restart of the browser.

| Problem | Settings to try, in this order |
| ------- | ------------------------------ |
| Part of a page is missing | `uxpSharedGenericFilters`, `uxpHideBlockedBeforePaint`\* |
| An image, a video or an embedded frame is missing | `uxpHideBlockedBeforePaint`\*, `uxpSharedGenericFilters` |
| A page is blank, or its layout is broken | `uxpSharedGenericFilters`, `uxpScriptletsPerPage`\*, `uxpScriptFiltersInPage` |
| Buttons, menus or a player don't work | `uxpScriptletsPerPage`\*, `uxpScriptFiltersInPage` |
| A site says that you use an ad blocker | `uxpScriptFiltersInPage`, `uxpSharedGenericFilters`, `uxpHideBlockedBeforePaint`\* |
| Pages or images stop loading halfway | `uxpOffThreadResponses`\* |
| The browser stutters while a page loads | `uxpHideBlockedBeforePaint`\*, `uxpProceduralBeforePaint`, `uxpFastMessages`\* |
| The browser uses more memory than you would like, with few pages open | `uxpSharedGenericFilters` |
| A `requestheader=` filter doesn't work | `uxpRequestHeadersOnDemand`\* |
| Your `userContent.css` can't show an element again | `uxpSharedGenericFilters` |

These are the likeliest causes, not the only ones.

**Ads or empty boxes show for a moment, then go?** The settings are what prevents this, so check that these four are `true`: `uxpHideBlockedBeforePaint`, `uxpSharedGenericFilters`, `uxpProceduralBeforePaint` and `uxpFastMessages`. If they are, please report the page.

**You turned `uxpRefuseBlockedLoads` on?** Set it back to `false` first. It is off by default because it can change how a page behaves.

## None of these?

Set all of them to `false` and restart the browser.

- **The problem stays:** it isn't one of these changes. Please report it all the same, and say so.
- **The problem is gone:** set half of them back to `true` (but not `uxpRefuseBlockedLoads`), restart, and look again. Go on with the half which has the problem until one setting is left.

Once you are done, set them all back to their defaults.

## Other problems

**Pages wait when the browser starts.** uBO holds them until its filter lists are loaded, so that nothing gets past it. You can turn that off in the _Filter lists_ pane, "Suspend network activity until all filter lists are loaded": pages then wait less, but what they load before the lists are ready is not filtered.

**Another ad blocker is enabled.** Two of them filter every page twice and can break sites. Keep one. eMatrix is fine.

## Reporting a problem

Open the _Support_ pane of uBO's dashboard, or a [new issue](https://github.com/SecondCityOsD/uBlock/issues). Please say:

- the address of the page and what is wrong with it;
- which setting made the problem go away, if one did;
- your browser and its version;
- whether it also happens with uBO on Firefox, if you know.
