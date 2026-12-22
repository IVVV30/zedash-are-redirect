# zedash-are-redirect

zedash-are.com 的轉址站：任何網址都跳到 https://zedashare.com/are/ 。

- 用 GitHub Pages（Deploy from a branch：`main` / root）託管，HTTPS 由 GitHub 免費提供。
- `CNAME` 是自訂網域；`404.html` 與 `index.html` 相同，所以任何路徑都會轉過去。
- 為什麼不用 Namecheap 的 URL Redirect：它沒有 zedash-are.com 的 SSL 憑證，Chrome 用 https 開會卡住（2026-12-22 實測）。
- 網站本體在 `IVVV30/zedashare-web`。
