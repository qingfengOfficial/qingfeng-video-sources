# 清风影视源（qingfeng-video-sources）

清风工具箱「云端影视源」清单仓库，设计参考音源仓库 `qingfeng-music-sources`。

- `video-sources.json`：云端清单。应用进入视频模块/接口管理时读取，按 `added` 日期倒序列出，可实时刷新。
- `sources/*.py`：可直接被清风工具箱 Python 运行时加载的 TVBox Spider 脚本。
- 更新判定按清单声明的 `sha256` 与脚本实际内容哈希比较，不依赖版本号。
- `video-sources.json.sig`：清单的分离签名（ECDSA P-256 / SHA256withECDSA，与云端音源同一把内置公钥）；应用对远端清单 fail-closed 验签，验不过就回退内置兜底清单。修改清单后需重新签名：`openssl dgst -sha256 -sign <私钥> -out sig.raw video-sources.json && base64 -w 64 sig.raw > video-sources.json.sig`。

当前收录：

| id | 名称 | 日期 | 默认源 |
| --- | --- | --- | --- |
| kishuto-yfusion1 | Kishuto 九源融合版 | 2026-11-29 | 影探 / 小山 / 咕噜 / 橘汁 / 四源4K / 河豚 / 片帝 / 未来4K / 找剧 |
| kishuto-kish4 | Kishuto 九源精简稳定版 | 2026-11-22 | 同上（精简实现） |

脚本为第三方聚合脚本，仅作个人学习/测试；接口可用性随上游变化，内容版权归原站点所有。
