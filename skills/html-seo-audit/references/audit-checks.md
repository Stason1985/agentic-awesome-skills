# Audit checks

Each check below has one fixed rule and one fixed priority. The rules are applied to the markup as it is given; no check depends on network access or on a rendering engine.

Notation used in the "Rule" column:

- *present* — the element or attribute exists in the markup.
- *absent* — the element or attribute does not exist in the markup at all.
- *n* — the count of matching elements in the markup.

## Metadata

| # | Element | Rule | Priority when it fails |
| --- | --- | --- | --- |
| 1 | `<title>` | Must be present. Exactly one `<title>` is expected; a second one is a duplicate and is reported as P1. | P0 |
| 2 | `<title>` length | Target window 30-65 characters. Above the window: P1. Below the window: P2. | P1 / P2 |
| 3 | `<meta name="description">` | Must be present. Exactly one is expected; a second one is a duplicate and is reported as P1. | P0 |
| 4 | `<meta name="description">` length | Target window 70-160 characters. Above the window: P1. Below the window: P2. | P1 / P2 |
| 5 | `<link rel="canonical">` | Must be present with a `href`. | P1 |
| 6 | `<meta name="robots">` | Optional, but its absence is reported as P2. A present value is only read, not judged. | P2 |
| 7 | `<meta name="viewport">` | Must be present. | P1 |
| 8 | `<meta property="og:*">` | Optional, but the absence of Open Graph tags is reported as P2. | P2 |
| 9 | `<html lang="...">` | The `lang` attribute is recommended. Its absence is reported as P2. | P2 |

## Headings

| # | Element | Rule | Priority when it fails |
| --- | --- | --- | --- |
| 10 | `<h1>` | At most one `h1`. More than one `h1` is reported as P1. Zero `h1` is reported as P2, because the main heading may legitimately sit in a component that is out of scope. | P1 / P2 |
| 11 | Heading order | The heading levels must not skip a level on the way down (for example `h2` followed by `h4`). A skip is reported as P2. | P2 |
| 12 | Heading text | Two headings with identical text are reported as P1. | P1 |

## Images

| # | Element | Rule | Priority when it fails |
| --- | --- | --- | --- |
| 13 | `<img alt>` | Every `<img>` must carry an `alt` attribute. A missing `alt` attribute is P1. | P1 |
| 14 | `<img alt="">` | An empty `alt` is acceptable only for a decorative image. Without a way to tell intent from markup, an empty `alt` is reported as P2 and the report states that it may be intentional. | P2 |

## Links

| # | Element | Rule | Priority when it fails |
| --- | --- | --- | --- |
| 15 | Anchor text | Every `<a>` needs anchor text. A link whose visible text is empty is P1, unless it wraps an image with a non-empty `alt`, in which case the `alt` counts as the anchor text. | P1 |

## Reporting format

For every finding, produce four fields in this order:

1. **Priority** — P0, P1 or P2.
2. **Statement** — one line, naming the element and what is wrong with it.
3. **Fix** — the concrete change, with the element or attribute to add, change or remove.
4. **Evidence** — the observed counts or values: title length, description length, number of headings, number of images, number of links, or the duplicated heading text.

Close the report with:

- totals per priority and overall;
- the counts that the findings rest on (titles, descriptions, headings, images, links);
- a list of checks that could not be performed, if the markup was partial.

## Boundaries

- Length limits are counted in characters of the element's text content, whitespace included.
- Attribute matching is case-insensitive, as HTML requires.
- Elements are counted per element; repeated elements in `<head>` are duplicates, not a single element.
- Nothing in this file instructs the reader to fetch a URL, install a package or run a command.
