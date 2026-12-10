<h3 align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Logo"/><br/>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
	Catppuccin for <a href="https://www.gitkraken.com/kepler">Kepler</a>
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0px"/>
</h3>

<p align="center">
	<a href="https://github.com/m40Jc001/kepler/stargazers"><img src="https://img.shields.io/github/stars/m40Jc001/kepler?colorA=363a4f&colorB=b7bdf8&style=for-the-badge"></a>
	<a href="https://github.com/m40Jc001/kepler/issues"><img src="https://img.shields.io/github/issues/m40Jc001/kepler?colorA=363a4f&colorB=f5a97f&style=for-the-badge"></a>
	<a href="https://github.com/m40Jc001/kepler/contributors"><img src="https://img.shields.io/github/contributors/m40Jc001/kepler?colorA=363a4f&colorB=a6da95&style=for-the-badge"></a>
</p>

<p align="center">
	<img src="assets/preview.webp"/>
</p>

## Previews

<details>
<summary>🌻 Latte</summary>
<img src="assets/latte.webp"/>
</details>
<details>
<summary>🪴 Frappé</summary>
<img src="assets/frappe.webp"/>
</details>
<details>
<summary>🌺 Macchiato</summary>
<img src="assets/macchiato.webp"/>
</details>
<details>
<summary>🌿 Mocha</summary>
<img src="assets/mocha.webp"/>
</details>

## Usage

1. Download [`themes/catppuccin.json`](themes/catppuccin.json). The one file holds all four flavors.
2. In Kepler, open **Settings** > **Appearance** and click **Open themes folder** (`~/.kepler/themes`).
3. Move `catppuccin.json` into that folder. Kepler loads it right away.
4. Pick **Catppuccin Latte**, **Frappé**, **Macchiato** or **Mocha** under **Your themes**.

## Building

The theme is generated with [whiskers](https://github.com/catppuccin/whiskers):

```sh
whiskers kepler.tera
```

## 🙋 FAQ

- Q: **_"Why are some colors not exactly the Catppuccin palette?"_**\
  A: Kepler refuses to load a theme that misses WCAG 2.2 AA contrast (4.5:1 for text, 3:1 for indicators and control borders), so a color that falls short is moved to the nearest HSL lightness that clears the floor, keeping its hue and saturation. Every such color is listed in the `adjust` table at the top of [`kepler.tera`](kepler.tera). Mocha needs almost none; Latte needs the most, since its accents sit close to its light surfaces.

## 💝 Thanks to

- [m40Jc001](https://github.com/m40Jc001)

&nbsp;

<p align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" />
</p>

<p align="center">
	Copyright &copy; 2021-present <a href="https://github.com/catppuccin" target="_blank">Catppuccin Org</a>
</p>

<p align="center">
	<a href="https://github.com/catppuccin/catppuccin/blob/main/LICENSE"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8"/></a>
</p>
