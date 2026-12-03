# drn-webfonts

紅鼻子醫生網頁系統使用的網頁字型。

## 思源柔黑體（Gen Jyuu Gothic）

- 由 Gen Jyuu Gothic Regular（400）與 Medium（500）切成依 unicode-range 分包的 woff2，瀏覽器只下載頁面上用到的字所在的分包。
- 分包範圍沿用 Google Fonts 繁體中文字型的切法。

使用方式：

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/<帳號>/drn-webfonts@v1.0.0/genjyuu-gothic.css">
```

```css
font-family: "Gen Jyuu Gothic", "PingFang TC", "Microsoft JhengHei", sans-serif;
```

## 授權

字型依 SIL Open Font License 1.1 授權，見 [OFL.txt](OFL.txt)。本儲存庫只提供網頁用的分包，不單獨販售。
