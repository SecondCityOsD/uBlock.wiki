The port runs uBlock Origin's own code: the same filtering engine, filter syntax, filter lists, popup, dashboard, element picker and logger. This page is about the parts it does its own way.

- [How it runs](#how-it-runs)
- [Hidden before you see it](#hidden-before-you-see-it)
- [Less work for each page](#less-work-for-each-page)
- [Off by default](#off-by-default)
- [Smaller differences](#smaller-differences)

The figures were measured when each change was made, on Pale Moon 35.1 and Basilisk 2026.11.01, most of them on test pages. Yours will differ.

## How it runs

uBO is a WebExtension, a kind of add-on which Pale Moon and Basilisk don't support. The port adds a layer which offers uBO the same interface, built on what these browsers have had for their own add-ons. The features which uBO has only on Firefox work here too: HTML filtering, `replace=` filters, CNAME uncloaking, and holding a page's requests at launch until uBO is ready.

Two things set these browsers apart from today's Firefox, and explain most of this page:

- **Pages and add-ons share one process and one main thread.** Whatever uBO does while a page loads, the page waits for.
- **An add-on can reach much deeper into the browser** than a WebExtension can.

## Hidden before you see it

### Blocked images and frames

_Setting: `uxpHideBlockedBeforePaint`_

- **On Firefox:** uBO learns that an image was blocked once its load has failed, then hides its empty box.
- **Here:** the browser asks uBO before the load starts, and tells it which element it is for. The element is hidden at once.
- **Gain:** the empty box stayed for 0.1 s on a calm page and 0.7 s on a busy one. Now it never shows, and the page around it doesn't jump.
- **Cost:** some work for each image and frame: 6 to 90 ms in all for a page of the real sites measured.

### Generic cosmetic filters

_Setting: `uxpSharedGenericFilters`_

Generic cosmetic filters are those meant for every site, such as `##.ad-banner`. The default lists have about 13,000.

- **On Firefox:** uBO looks through each page for the classes and ids it uses, then adds the filters which match.
- **Here:** all of them are in style sheets which the browser reads once and shares between all pages. A page has them before it shows anything.
- **Gain:** on first visits to one news site, ads stayed on screen for almost 3 s. Now they never show. Pages are no longer searched either.
- **Cost:** about 7 MB of memory once, and about 3 MB more for each other kind of page open (old-style "quirks" pages, pages with inline SVG). Each page and frame then takes about 0.2 MB less, so with some 35 to 40 of them open it evens out.

Adblock Plus once did something similar, and it cost several megabytes for every page and frame; uBO was designed to avoid that. The browser engine has since learned to share such a sheet between pages, and UXP kept that ability.

What you may notice:

- An element which a page adds late is hidden at once.
- An element is hidden even if it shares its class with the page's body, where uBO on Firefox leaves the filter out. The body itself is never hidden this way.
- A `userContent.css` can't show again what these filters hide.

A site whose own filters show an element again (a `:style()` filter which sets `display`) gets its generic filters the way uBO does it on Firefox.

### Procedural filters

_Setting: `uxpProceduralBeforePaint`_

Procedural filters are those which look at more than CSS can, such as `##.post:has-text(Sponsored)`.

- **Before:** these browsers give a page which isn't painted yet very few chances to run this work, so a match could show for a moment before it went.
- **Here:** until its first paint, the page gets those chances much more often.
- **Gain:** on a test page in Pale Moon, a match showed for 8 to 30 ms on 7 visits out of 8. Now on none.

### Filtered scripts

_Setting: `uxpScriptFiltersInPage`_

Some filters take an inline script out of a page by its text: `##^script:has-text(...)`. Most of the HTML filters in uBO's lists are of this kind.

- **On Firefox:** uBO collects the whole page, takes the script out, then hands the page to the browser. Nothing shows until the last part has arrived.
- **Here:** the page loads as it arrives, and the script is stopped just before it would run.
- **Gain:** with a page whose second half came 2 s late, something showed after 0.2 s instead of more than 2 s.

Pages with other HTML filters, and all pages while the logger is open, are filtered as on Firefox.

## Less work for each page

### Scriptlets

_Setting: `uxpScriptletsPerPage`_

- **On Firefox:** each page and frame gets every scriptlet which may apply somewhere on its site, and works out which ones do.
- **Here:** uBO makes that choice as the page starts, and gives it only those.
- **Gain:** about 170 KB of memory less for each page and frame, and their scripts start about 8 ms sooner.

With this setting off, filters meant for the frames in a site's pages (`example.com>>##+js(...)`) don't work on these browsers.

### Messages

_Setting: `uxpFastMessages`_

uBO's script in a page and its background page talk to each other all the time. On these browsers, each message waited its turn behind the page's own work: 0.3 s on average on a busy page, and up to 1.9 s. They now arrive right after the code which sent them.

### Pages and images on their own threads

_Setting: `uxpOffThreadResponses`_

The browser can read pages and decode images away from the main thread, but not while an add-on listens to every response. The port now listens only when something needs it. This brings it closer to Firefox, where uBO never had this cost.

- **Gain:** on a page of 40 large photos, about 80 ms less work on the main thread. The last photo showed after 832 ms instead of 942 in Basilisk; in Pale Moon the difference was small (974 instead of 988).

### Request headers

_Setting: `uxpRequestHeadersOnDemand`_

uBO keeps the headers of requests for its `requestheader=` filters. Here they are read from the request at the moment a filter asks for them, which is almost never. On a test page of about 215 requests, it took more than a third off the calls into uBO.

## Off by default

### Refusing blocked scripts and style sheets

_Setting: `uxpRefuseBlockedLoads`_

A blocked script can be refused before its request exists, instead of being blocked as a request. Pages with many ad scripts at their top are read faster: 12 to 14 ms instead of 48 to 60 for 15 of them.

It is off because it moves away from what uBO does on Firefox: each allowed script and style sheet is checked twice, which cost 30 to 52 ms on the test page, a refused script's error comes a little later than the page expects, and the number of blocked requests is lower.

## Smaller differences

- **Filter lists** are compiled, and the network filters built, in a worker, so that the browser stays usable meanwhile.
- **Startup:** when a part of uBO's startup fails, the rest still runs, blocking works, and your selection of lists is kept.
- **The number on the icon** can sit in any of its corners: _Settings_, "Position of the number on the icon".
- **Other ad blockers:** uBO tells you when another one is enabled, the legacy uBlock Origin 1.16 included, and offers to disable it. eMatrix can stay.
- **"Cloud storage"** stays on your computer, as these browsers have no sync service for add-ons.
