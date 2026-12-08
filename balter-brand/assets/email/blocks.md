# E-mail blocks (section 13) — copy these into Brevo `raw-html` blocks

These are the inner HTML of Brevo **HTML blocks** (`type: raw-html`), set in Brevo's Entwickler-Modus (developer mode)
or pasted into an HTML block. They are **never** sent through the Brevo API as a campaign's `htmlContent` (that turns a
drag-and-drop campaign into a raw-HTML campaign for good). Replace every `{…}` placeholder. Image URLs are the ones Brevo
gives after upload in the content library (Inhaltsbibliothek, `app.brevo.com/content-hub`). Measured in the GET NORD 2026 look-back, December 2026.

Shared values:
- `F` = `font-family:Inter,Helvetica,Arial,sans-serif;`
- `SG` = `font-family:Science Gothic,Arial Black,Arial,sans-serif;`
- The design's `fonts:` list (Entwickler-Modus) must contain
  `https://fonts.googleapis.com/css2?family=Science+Gothic:wght@700&family=Inter:wght@400;500;600;700&display=swap`.

## 1 · Hero card (one block per breakpoint)

| | desktop | mobile |
|---|---|---|
| inset (outer padding) | 20px | 12px |
| radius | 24 | 20 |
| card height | 370 | 340 |
| title size | 40 | 24–28 (two lines at most; measure) |
| top spacer | height − text block (desktop 211 for a two-line 40 px title) | same rule (226 for a two-line 24 px title) |
| side padding of the text | 30px | 20px |
| bottom padding of the text (`{BOTTOM}`) | 36 | 28 |

```html
<div style="padding:0 {INSET};"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border-collapse:separate;">
<tr><td background="{PHOTO_URL}" bgcolor="#000000" height="{H}" valign="top" align="center"
 style="background-color:#000000;background-image:url({PHOTO_URL});background-size:cover;background-position:center bottom;background-repeat:no-repeat;border-radius:{R}px;height:{H}px;text-align:center;">
 <div style="height:{SPACER}px;line-height:{SPACER}px;font-size:1px;">&nbsp;</div>
 <div style="padding:0 {SIDE} {BOTTOM}px {SIDE};">
  <p style="margin:0;font-size:12px;line-height:1.55;"><span style="color:#fb824b;{F}font-size:12px;">●</span><span style="color:#ffffff;{F}font-size:12px;font-weight:500;letter-spacing:0.08em;text-shadow:0 1px 8px rgba(0,0,0,0.5);"> {KICKER}</span></p>
  <h1 style="margin:12px 0 0 0;font-size:{T}px;line-height:1.15;"><span style="color:#ffffff;{SG}font-size:{T}px;font-weight:700;text-shadow:0 2px 16px rgba(0,0,0,0.45);">{TITLE}</span></h1>
 </div></td></tr></table></div>
```
The photo file is darkened where the text sits: 8 % black overall, a ramp from 35 % of the height down to 92 % at the
bottom. The black `bgcolor` is what Outlook (no background images) and dark mode show under the white text.

## 2 · Rounded photo or GIF (one block, both breakpoints)

```html
<div style="padding:0 20px;"><img src="{URL}" width="560" alt="{ALT_DE}" style="display:block;width:100%;max-width:560px;height:auto;border:0;border-radius:16px;"></div>
```

## 3 · Document cards (one block, both breakpoints)

One `<tr>` per document, an 8 px spacer row between cards. The chevron is a PNG: black circle, white chevron, drawn at
256 px, saved at 64 px, shown at 32 px, nudged 2.5 % right for the optical centre.

```html
<div style="padding:0 20px;"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border-collapse:separate;">
<tr><td bgcolor="#f2f2f2" style="background-color:#f2f2f2;border-radius:16px;padding:10px 14px 10px 10px;">
 <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"><tr>
  <td width="52" valign="middle" style="width:52px;"><a href="{LINK}" target="_blank" style="text-decoration:none;"><img src="{COVER_URL}" width="52" height="72" alt="Titelseite {NAME}" style="display:block;width:52px;height:72px;border:0;border-radius:6px;"></a></td>
  <td valign="middle" style="padding:0 10px 0 14px;"><a href="{LINK}" target="_blank" style="text-decoration:none;"><span style="display:block;color:#000000;{F}font-size:15px;font-weight:600;line-height:1.3;">{NAME}</span><span style="display:block;margin-top:4px;color:#666666;{F}font-size:13px;line-height:1.4;">{KIND}</span></a></td>
  <td width="32" align="right" valign="middle" style="width:32px;"><a href="{LINK}" target="_blank" style="text-decoration:none;"><img src="{CHEVRON_URL}" width="32" height="32" alt="Öffnen" style="display:block;width:32px;height:32px;border:0;"></a></td>
 </tr></table></td></tr>
<tr><td height="8" style="height:8px;line-height:8px;font-size:1px;">&nbsp;</td></tr>
<!-- next card … -->
</table></div>
```

## 4 · Text blocks (Brevo `text` blocks — set size and line-height on the element, not only the span)

```html
<p style="margin:0;font-size:12px;line-height:1.55;"><span style="color:#fb824b;{F}font-size:12px;">●</span><span style="color:#666666;{F}font-size:12px;font-weight:500;letter-spacing:0.08em;"> {KICKER}</span></p>
<h2 style="margin:0;font-size:24px;line-height:1.15;"><span style="color:#000000;{SG}font-size:24px;font-weight:700;">{TITLE}</span></h2>
<p style="margin:0;font-size:16px;line-height:1.55;"><span style="color:#000000;{F}font-size:16px;font-weight:400;">{BODY}</span></p>
```
On a black row: title 22 px white, body `#e5e5e5`, kicker `#a3a3a3`.

## 5 · Buttons (Brevo `text-button` blocks)

Label markup inside the button: `<p style="margin:0;font-size:15px;line-height:20px;text-align:center;"><span style="{F}font-size:15px;line-height:20px;font-weight:700;">{LABEL}</span></p>`
— no `<strong>`, no trailing `&nbsp;`. Button: radius 10px, padding 9px top / 15px bottom (Brevo adds about 3 px above
the label), then measure in the preview until the label sits 13 px from the top and from the bottom.
Colours: black `#000000` with white text; the one orange `#fb824b` button with black text; on a black row, white with
black text.

## 6 · Gallery GIF

840 × 630 px (shown at 560), at most 1.5 MB, one global palette, frames joined by a wipe from the right
(14 frames × 40 ms, ease-in-out), hold 2400 ms per photo, loop. Portrait photos: two side by side, 416 × 630 each,
8 px gutter, uncropped. First frame works alone (Outlook desktop shows only it).
