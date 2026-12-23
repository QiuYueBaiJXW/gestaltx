# GestaltX 重签名

上游 [huami1314/GestaltX](https://github.com/huami1314/GestaltX)（GPL-3.0）v1.2.4
未签名 IPA，用自己的分发证书 + Ad Hoc 描述文件在 GitHub Actions 手动重签名，
包名改为 com.qiuyuebai.gestaltx（分享扩展 com.qiuyuebai.gestaltx.ShareExtension），
主 App 与扩展共用 App Group group.com.qiuyuebai.gestaltx。

签名只手动触发 sign.yml；签好包在 ota/，OTA 安装走自托管 Funnel 页面。
