# Nelô kēļ before and after

A reader who spots **kōtmā** in the national anthem can now look it up from the top of the page and share [the result, “homeland”](https://quarterback.github.io/kels/#/dictionary?q=k%C5%8Dtm%C4%81). On the original mobile site, the search field disappeared. Readers had to open the dictionary first.

Nelô kēļ is a reference site for the constructed language Nelôxi. The examples below show how Scrumptious UI informed a revision of the site, from the home page to the tools readers use to generate names and convert numbers.

| Before | After |
| --- | --- |
| [![The original phone home page shows a title and a stack of section links.](before/home-390.png)](before/home-390.png) | [![The revised phone home page has a dictionary field, a coursebook link and a bilingual example.](after/home-390.png)](after/home-390.png) |

## What the layout check caught

The settlements directory listed 255 places. On a 390-pixel screen, the page occupied 443 pixels. It also hid six columns, including the region and the name outsiders use for each place.

The revised page fits the screen. Readers can filter by region, naming and terrain, then scroll within the table to reach all nine columns. National figures are still available above the filters.

| Before | After |
| --- | --- |
| [![The population summary extends off the screen and a long list of regions pushes results below the fold.](before/settlements-390.png)](before/settlements-390.png) | [![The filters and first row of results fit on the first phone screen.](after/settlements-390.png)](after/settlements-390.png) |

## Compare all 13 views

Choose a screenshot to see it at full size. For a side-by-side viewer, open [index.html](index.html) in a browser from a local copy of this folder. It works offline with the two image folders.

| View | Phone, 390 × 840 | Desktop, 1,360 × 840 |
| --- | --- | --- |
| Home | [Before](before/home-390.png) · [After](after/home-390.png) | [Before](before/home-1360.png) · [After](after/home-1360.png) |
| Learn | [Before](before/learn-390.png) · [After](after/learn-390.png) | [Before](before/learn-1360.png) · [After](after/learn-1360.png) |
| Dictionary | [Before](before/dictionary-390.png) · [After](after/dictionary-390.png) | [Before](before/dictionary-1360.png) · [After](after/dictionary-1360.png) |
| Grammar | [Before](before/grammarhub-390.png) · [After](after/grammarhub-390.png) | [Before](before/grammarhub-1360.png) · [After](after/grammarhub-1360.png) |
| Reader | [Before](before/readerhub-390.png) · [After](after/readerhub-390.png) | [Before](before/readerhub-1360.png) · [After](after/readerhub-1360.png) |
| Standards and dialects | [Before](before/standards-390.png) · [After](after/standards-390.png) | [Before](before/standards-1360.png) · [After](after/standards-1360.png) |
| World | [Before](before/worldhub-390.png) · [After](after/worldhub-390.png) | [Before](before/worldhub-1360.png) · [After](after/worldhub-1360.png) |
| College | [Before](before/collegehub-390.png) · [After](after/collegehub-390.png) | [Before](before/collegehub-1360.png) · [After](after/collegehub-1360.png) |
| Civil name generator | [Before](before/namegen-390.png) · [After](after/namegen-390.png) | [Before](before/namegen-1360.png) · [After](after/namegen-1360.png) |
| National anthem | [Before](before/anthem-390.png) · [After](after/anthem-390.png) | [Before](before/anthem-1360.png) · [After](after/anthem-1360.png) |
| Settlements | [Before](before/settlements-390.png) · [After](after/settlements-390.png) | [Before](before/settlements-1360.png) · [After](after/settlements-1360.png) |
| City name generator | [Before](before/toponyms-390.png) · [After](after/toponyms-390.png) | [Before](before/toponyms-1360.png) · [After](after/toponyms-1360.png) |
| Number converter | [Before](before/numbers-390.png) · [After](after/numbers-390.png) | [Before](before/numbers-1360.png) · [After](after/numbers-1360.png) |

## What changed across the site

| Before | After |
| --- | --- |
| [![The original desktop layout uses a sidebar and cards for each section.](before/home-1360.png)](before/home-1360.png) | [![The revised layout puts section links in the header and groups direct links by topic.](after/home-1360.png)](after/home-1360.png) |

The review covered navigation as well as screen layout. The original site had an English index and several grammar modules that readers couldn’t reach from their section pages. The revised directories link to all 144 destinations. The three standalone tools also have links back to the main site.

## How we checked the work

The review used Scrumptious UI 0.3.1 from npm and the 0.5.0 comparison tools from GitHub. Prosekeep, Red Pen Editor and Plain Language Default helped identify repeated instructions and long sentences. The site’s maintainers can rebuild all three tools from their templates. The dictionary data, language manuscripts and anthem files stayed intact.

The [Scrumptious UI 0.5.0 checker](https://github.com/quarterback/scrumptious-ui/tree/a0a5e03d65adef381c256d29956613e4ba117959/skills/scrumptious-ui/scripts) measured each of the 13 views at 19 widths from 320 to 1,600 pixels. The table counts how many of the 247 combinations triggered each finding. The limit of eight text sizes is a Scrumptious UI style rule. A single combination can trigger several findings.

| Automated finding | Before | After |
| --- | ---: | ---: |
| Page wider than the screen | 18 | 0 |
| Text below the contrast target | 57 | 0 |
| More than eight text sizes | 247 | 0 |

[View the measurements by page and width](measurements.csv). The review measured page layout and contrast. It did not measure how quickly people completed tasks.

The review also tested keyboard navigation, clearing a failed search, reopening a bookmarked chapter, sorting settlements, copying generated names and converting numbers. A separate pass checked all 144 destinations at 320 and 1,360 pixels.

## Source versions

[Original site](https://github.com/quarterback/kels/tree/036573ef72ee96d3e6a28e0ea0861e1abd62bd40) · [Revised site](https://github.com/quarterback/kels/tree/f0455d3a5ec7d797940fc486490ec82dc5fcc9a7) · [Kels pull request 71](https://github.com/quarterback/kels/pull/71)

The screenshots show the first 840 pixels of each page in Chromium 158. Both versions used the light theme, system fonts and the same starting values for the name generators. Both versions use the same dictionary query, *kōtmā*. The automated checks used a 900-pixel window height.
