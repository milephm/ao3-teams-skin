# microsoft teams ao3 site skin

<img src="preview.jpg" alt="AO3 skin preview" width="100%" />

## quick install
### for pc:
1. copy `single-install/teams-single-dark.css` (always dark) or `single-install/teams-single-light.css` (always light).
2. on ao3, go to **Dashboard -> Skins -> Create Site Skin** and paste the whole file.
3. leave **What it does:** *add on to archive skin* and **Media:** *all*.
4. save, then click **use**.

this version has no automatic dark mode and no phone layout. ao3 removes `@media` from skin code, so those need the full install.

### for phone/tablet

same steps, but use `single-install/teams-mobile-dark.css` or `single-install/teams-mobile-light.css`, and set **Media** to `only screen and (max-width: 62em)` only.

- on phones and tablets you get the phone layout (bottom tab bar, full-screen filters, dashboard chips).
- on a computer you get plain ao3, since only one skin can be in use. set media to *all* instead if you want the phone layout everywhere.
- no automatic dark mode: pick dark or light.

## full install

1. go to **Dashboard -> Skins -> Create Site Skin** and create three skins: `Teams Base`, `Teams Midsize` and `Teams Narrow` by:
   - copy and paste matching file from `skin/` folder 
   - under **Advanced**, set **What it does** to *add on to archive skin*
   - under **Media**, tick **only** the media listed from the table below. 

| file | Media (choose @media) |
|---|---|
| `skin/teams-base.css` | all |
| `skin/teams-midsize.css` | only screen and (max-width: 62em) |
| `skin/teams-narrow.css` | only screen and (max-width: 42em) |
2. **create the wrapper skin `Teams`:**
   - paste `teams-dark.css`;
   - set **Media** to `(prefers-color-scheme: dark)` only;
   - under **Advanced -> Parent Skins**, add in this order: `Teams Base`, `Teams Midsize`, `Teams Narrow`.
   <img src="settings.png" alt="Ao3 settings" width="100%" />

3. click **use** on `Teams`.

dark mode follows your system setting. to always use dark, set the `Teams` skin's media to `all`.

## notes

- all icons are images hosted by Icons8, so they show up on every device. 