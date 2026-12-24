<!-- markdownlint-disable MD013 -->
# Social media filter: check widgets and related scripts

The policy section "Social media filters" in the
[AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)
covers the AdGuard Social Media filter.

## Policy scope

The Social Media filter blocks social media widgets on third-party sites. The
widgets include Like and Share buttons, group widgets, recommendations, and
similar widgets.

Limitations:

- Do not block widgets that are part of site content or function, such as
  comments, embedded posts, polls, or social login widgets.
- Do not block links to a site's social media pages.

## What to check

- Inspect page elements for social share, like, follow, group, recommendation,
  and embed widgets.
- Check the JavaScript resources for social SDKs and related chat SDKs. Record
  the script hosts and the elements they create.
- Capture network requests for social SDK hosts, social embed APIs, and widget
  iframes.
- Decide whether a widget is content or function, such as comments, embedded
  posts, polls, or login. Leave those out.
- Check one page of each page type, the mobile version, and one more language
  version.

## Steps

1. Open the reported site with the filters from the report active.
2. Take screenshots of each social widget and the surrounding content.
3. Capture network requests. Select social SDK, embed, and widget requests.
4. Inspect script resources and iframes for social and chat SDK hosts.
5. Record the selector for each widget and the script that creates it.
6. Compare each finding with the policy limitations.
7. Record each finding, then use the `writing-filter-rules` skill.

## Examples
