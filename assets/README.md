# 外部 AI PNG 美术素材替换目录

将 AI 生成的透明底 PNG 放入以下子目录，然后在 `src/config/appConfig.ts` 将 `ASSET_CONFIG.USE_EXTERNAL_PNG_ASSETS` 设为 `true` 即可无痛替换默认 SVG（未放入的文件会自动回退到内置高细节 SVG）：

- `rooms/`：空房间等距背景图（推荐 1200×1240）
  - `bedroom-empty.png`
  - `terrace-empty.png`
  - `closet-empty.png`
- `furniture/`：变身后的透明底立体家具图（推荐 512×512）
  - 第 1 关：`bedroom-rug.png`, `bedroom-bed.png`, `bedroom-vanity.png`, `bedroom-mirror.png`, `bedroom-beanbag.png`, `bedroom-lamp.png`, `bedroom-plant.png`, `bedroom-gramophone.png`, `bedroom-mystery.png`
  - 第 2 关：`terrace-rug.png`, `terrace-sofa.png`, `terrace-tea-table.png`, `terrace-cat.png`, `terrace-lemon-tree.png`, `terrace-parasol.png`, `terrace-lights.png`, `terrace-telescope.png`
  - 第 3 关：`closet-rug.png`, `closet-wardrobe.png`, `closet-island.png`, `closet-dress.png`, `closet-shoes.png`, `closet-chandelier.png`, `closet-perfume.png`, `closet-musicbox.png`
- `stickers/`（可选）：单独定制平面贴纸图；如不放则自动复用 `furniture/` 同名图并叠加白色模切边与卷角质感。
