# BAYC 无聊猿 · 全量 10000 只（以太坊原版）

Bored Ape Yacht Club（BAYC，以太坊主网 `0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d`）全部 10000 只，编号 0–9999。

## 目录

- `jpg/0000.jpg` … `jpg/9999.jpg` —— 512×512 JPG（q88，平均 ~34KB/张，共约 345MB）
- `traits.json` —— 每只的完整属性（Background / Fur / Eyes / Mouth / Clothes / Hat / Earring），外加 `image_cid` 和 `rarity_score` / `rarity_rank`

## 打包下载

整包 345MB，切成 3 卷放在 Release `v1-bayc-10000`：

```
cat bayc-10000-512px-jpg.zip.part* > bayc.zip
sha256sum bayc.zip   # 校验值见 SHA256SUMS.txt
```

## 来源

- 元数据：`ipfs://QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/<id>`
- 原图：元数据里的 `image` CID，631×631 RGBA PNG
- 本仓库 jpg 从 631 PNG 缩到 512

## 注意

- Yuga Labs 官方美术资产，版权归 Yuga Labs。仅作内部参考 / 机制研究，不要当自家原创对外发行或宣传。
- `rarity_rank` 是按「各属性出现频率倒数求和」算的展示用稀有度，与官方 rarity 口径可能略有差异。
