# LIZI Air · 更多资源下载

Windows 普通版可在应用内按需下载。若下载中断，请先退出应用，按下表将文件放入 `%APPDATA%\LIZI\models` 下对应目录，保留文件名，再重新打开应用。

| 用途 | 文件 | 放置目录 |
|---|---|---|
| 分轨 · K 歌、重混、混音套件 | [UVR-MDX-NET-Inst_HQ_3.onnx](https://github.com/woshi32s/liziair-models/releases/download/voiceswap-models/UVR-MDX-NET-Inst_HQ_3.onnx) | `models 根目录` |
| RVC 共用底座 | [contentvec_768l12.onnx](https://github.com/woshi32s/liziair-models/releases/download/voiceswap-models/contentvec_768l12.onnx)、[rmvpe.onnx](https://github.com/woshi32s/liziair-models/releases/download/voiceswap-models/rmvpe.onnx) | `voiceswap` |
| 咕咕嘎嘎 | [tomori.onnx](https://github.com/woshi32s/liziair-models/releases/download/voiceswap-models/tomori.onnx) | `voiceswap/voices` |
| 曼波 | [manbo.onnx](https://github.com/woshi32s/liziair-models/releases/download/voiceswap-models/manbo.onnx) | `voiceswap/voices` |
| 零样本换声 · 6 个文件都需要 | [mel_basis.npy](https://github.com/woshi32s/liziair-models/releases/download/seedvc-v2-fp16/mel_basis.npy)、[regulator.onnx](https://github.com/woshi32s/liziair-models/releases/download/seedvc-v2-fp16/regulator.onnx)、[campplus.onnx](https://github.com/woshi32s/liziair-models/releases/download/seedvc-v2-fp16/campplus.onnx)、[estimator.onnx](https://github.com/woshi32s/liziair-models/releases/download/seedvc-v2-fp16/estimator.onnx)、[vocoder.onnx](https://github.com/woshi32s/liziair-models/releases/download/seedvc-v2-fp16/vocoder.onnx)、[content.onnx](https://github.com/woshi32s/liziair-models/releases/download/seedvc-v2-fp16/content.onnx) | `voiceswap/seedvc-fp16` |

普通混音与重混支持导出 WAV。AI 合成人声仅限本机试听，在混音套件切回原唱后可导出普通混音。

- [零样本换声上游说明、许可与校验值](https://github.com/woshi32s/liziair-models/releases/tag/seedvc-v2-fp16)
- [游戏资源与清单](https://github.com/woshi32s/liziair-models/releases/tag/games-v1)由客户端管理，普通版已内置。
- [返回 LIZI Air 主仓库](https://github.com/woshi32s/liziair)
