# edge-kit-heying

合影形态公开发布仓：签名清单（`pykit/assets/assets.json` +
`assets.json.sig`）、引擎变体与隧道模块（`pykit/assets/lib/`）、
thin 启动器（`app.py` / `index.js`）。

由私有仓 `atryhk/heying` 的 CI 同步发布；清单 Ed25519 签名，
启动器验签不过拒绝下载。部署只上传启动器即可，128MB 形态
只推 Python 启动器并设 `ENGINE_VARIANT=128`。
