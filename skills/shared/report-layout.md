# Report layout

Each stage's HTML report follows these file rules, escaping and stylesheet.
The stage's report reference owns its sections, and
[report saving](report-saving.md) owns where it goes.

## File rules

Use `<!doctype html>`, UTF-8, a responsive viewport, a `<title>`
and one `<style>` holding the [stylesheet](#stylesheet) exactly.
No scripts, resource elements, forms, event handlers or
resource-loading attributes; no CSS `url(`, `@import` or `@font-face`.
Add a CSP meta element before the style with
`default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none'`.
Links target `#id` or supplied HTTP(S) sources with `rel="noreferrer noopener"`
and `referrerpolicy="no-referrer"`. Escape their attributes, validate the scheme,
and label external sources as needing connectivity and permission.
Keep unsafe or unavailable URLs as escaped text.
Opening the report must make no network requests.

## Escaping

Escape every CLI string, turning `&`, `<`, `>`, `"` and `'` into `&amp;`,
`&lt;`, `&gt;`, `&quot;` and `&#39;` before adding report-owned markup.

## Stylesheet

Use semantic HTML, without inline styles or extra rules.

```css
:root{color-scheme:light dark;--fg:#292c2a;--muted:#60665f;--bg:#fafaf7;--panel:#fff;--soft:#f0f1ec;--line:#d6d9d1;--link:#315e72;--ok:#17623d;--ok-bg:#e5f4eb;--bad:#a02a32;--bad-bg:#fff0f0;--warn:#795413;--warn-bg:#fff6e4}
@media screen and (prefers-color-scheme:dark){:root{--fg:#e8eae4;--muted:#adb7ae;--bg:#151917;--panel:#202722;--soft:#29322b;--line:#3c473f;--link:#abd0df;--ok:#89d6a8;--ok-bg:#163628;--bad:#ffb0b5;--bad-bg:#40222b;--warn:#edc57f;--warn-bg:#382f1e}}
*{box-sizing:border-box}
body{margin:0 auto;max-width:72rem;padding:2rem 2rem 4rem;font:16px/1.5 system-ui,sans-serif;color:var(--fg);background:var(--bg);overflow-wrap:anywhere}
h1,h2,h3,h4{line-height:1.25;letter-spacing:-.02em}
h1{font-size:2rem;margin:0 0 .4rem}
h2{font-size:1.25rem;margin:1.75rem 0 .75rem}
h3{font-size:1.12rem;margin:1.5rem 0 .65rem}
h4{font-size:1rem;margin:1rem 0 .5rem}
p,ul,ol{margin:.65rem 0 1rem}
a{color:var(--link);text-underline-offset:.2em}
a:focus-visible,summary:focus-visible{outline:3px solid var(--link);outline-offset:4px;border-radius:3px}
nav{display:flex;flex-wrap:wrap;gap:.5rem 1rem;margin:.75rem 0}
nav a{display:inline-block}
dl{display:grid;grid-template-columns:minmax(8rem,1fr) 3fr;gap:.4rem 1.25rem;margin:.75rem 0}
dt{color:var(--muted)}
dd{margin:0;min-width:0}
table{width:100%;border-collapse:collapse;margin:.75rem 0;font-size:.9em}
th,td{padding:.55rem .65rem;border-bottom:1px solid var(--line);text-align:left;vertical-align:top;overflow-wrap:anywhere}
th{background:var(--soft);font-weight:650}
td.num{text-align:right;font-variant-numeric:tabular-nums;white-space:nowrap}
.yes,.no{display:inline-block;padding:.05rem .6rem;border-radius:999px;font-weight:600;font-size:.85em}
.yes{color:var(--ok);background:var(--ok-bg)}
.no{color:var(--bad);background:var(--bad-bg)}
.muted{color:var(--muted)}
section{padding:1.25rem 0;margin:1.5rem 0;border-top:1px solid var(--line)}
section>h3:first-child{margin-top:0}
header p{margin:.35rem 0}
.flag,.note{margin:1rem 0;padding:.85rem 1rem;border-radius:0 7px 7px 0}
.flag{border-left:3px solid var(--bad);background:var(--bad-bg)}
.note{border-left:3px solid var(--warn);background:var(--warn-bg)}
.labels p{white-space:pre-line}
.answer{padding:1rem 1.25rem;background:var(--soft);border-radius:8px}
details{border:1px solid var(--line);border-radius:8px;background:var(--panel);margin:1rem 0;padding:.75rem 1rem}
summary{cursor:pointer;font-weight:600}
details[open]>summary{margin-bottom:.75rem}
.table-scroll{overflow-x:auto;max-width:100%}
.table-scroll>table{min-width:40rem}
.table-scroll th{overflow-wrap:normal}
pre{margin:.5rem 0;padding:.85rem 1rem;background:var(--soft);border-radius:6px;white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.6 ui-monospace,Consolas,monospace}
meter{width:6rem;height:.8rem;margin-left:.5rem;vertical-align:middle}
.aggregates{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:.75rem;margin:1rem 0}
.aggregates>div{padding:1rem;border:1px solid var(--line);border-radius:8px;background:var(--panel)}
.aggregates dt{font-size:.8rem}
.aggregates dd{margin:0;font-size:clamp(1.35rem,4vw,2rem);font-weight:600;font-variant-numeric:tabular-nums}
.overview{font-size:.85rem;line-height:1.4}
.overview caption{text-align:left;color:var(--muted);margin-bottom:.5rem}
.overview :is(th,td){background:none;padding:.5rem .6rem}
.overview.rubric tbody :is(th,td){padding-block:1rem}
.overview thead th{font-size:.75rem;color:var(--muted);font-weight:500}
.overview th:first-child{width:52%}
.overview th[scope=row]{font-weight:600}
.overview td,.overview th~th{text-align:right;font-variant-numeric:tabular-nums;white-space:nowrap}
.overview a{color:inherit;text-decoration-color:var(--line)}
.overview small{display:block;color:var(--muted);font-weight:400}
@media(max-width:640px){body{padding:1.25rem .85rem 3rem;font-size:15px}h1{font-size:1.75rem}dl{grid-template-columns:1fr}dd{margin-bottom:.5rem}th,td{padding:.5rem}.answer{padding:.85rem}.aggregates>div{padding:.65rem}.overview th:first-child{width:40%}.overview :is(th,td){padding:.4rem .25rem}}
@media print{:root{color-scheme:light}body{max-width:none;padding:0;background:#fff}nav{display:none}details::details-content{display:block}h2,h3,h4,summary{break-after:avoid}tr{break-inside:avoid}a{color:inherit}}
```
