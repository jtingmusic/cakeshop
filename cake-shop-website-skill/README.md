# Cake Shop Website Skill｜蛋糕店網站

可放入 GitHub、供 Codex 重複使用的蛋糕店網站 Skill。附「小日子蛋糕室」一頁式 Demo，包含手機與電腦版面。

## 內附功能

- 甜點商品分類：慶祝蛋糕、切片甜點、常溫禮盒
- 六款示範商品及可開啟、關閉的商品詳情視窗
- 品牌故事、訂購流程、FAQ、門市資訊
- 手機折疊選單與響應式商品陳列
- 原創 SVG 蛋糕與禮盒示意插畫，無外部素材依賴

這是展示型網站，未串接付款、庫存、訂單後台或真正的預訂服務。示範品牌、規格與價格皆不代表真實販售資訊。

## 預覽

用瀏覽器開啟 `skills/cake-shop-website/assets/starter/index.html` 即可，無須安裝套件。

## 安裝 Skill

將 `skills/cake-shop-website` 整個資料夾複製到個人 Codex skills 目錄（通常為 `~/.codex/skills/`；若設定 CODEX_HOME，則使用該目錄下的 `skills/`），重新載入 skills 或開啟新對話。

也可以把 GitHub 儲存庫網址與 `skills/cake-shop-website` 路徑交給 skill-installer 安裝。

## 使用範例

```text
使用 $cake-shop-website，幫「花日甜點」製作蛋糕店一頁式網站。
主色是奶油白與莓果粉，主打生日蛋糕與切片甜點。
先使用示範商品，包含手機和電腦版面。
```

```text
使用 $cake-shop-website，套用以下店名、商品、價格與 LINE 訂購網址，完成後協助上線：……
```

## 結構

```text
skills/cake-shop-website/
├── SKILL.md
└── assets/starter/index.html
```

網站商品集中在 `cakes` 陣列，品牌色集中在 CSS 的 `:root`。Skill 內含客製化、訂購資訊、過敏原資料與部署指引。

## 放到 GitHub

解壓後將本資料夾內的 README、.gitignore 和 skills 資料夾上傳到儲存庫根目錄即可。本套件未建立 GitHub 儲存庫，未自動部署網站，也不含帳號憑證或其他網站識別。
