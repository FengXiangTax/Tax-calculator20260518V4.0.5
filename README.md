# 烽享企服官网（www.fengxiangld.com）

烽享财税旗下企业服务子品牌「烽享企服」官方网站，纯静态站点，部署在 GitHub Pages。

## 业务范围

5 大板块 16 项服务：

- **数字基建**：小程序开发、网站建设、AI 应用落地
- **流量与获客**：GEO 推广、大众点评运营、抖音点餐
- **餐饮数字化**：餐饮数字化系统、抖音点餐、微信小微点餐
- **工商财税**：公司/个体户注册、地址挂靠、代理记账、税务申报、商标注册、logo 设计
- **办公选址**：专注广州各区核心办公商圈

## 页面结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 官网首页 |
| `services.html` | 主营业务总览 |
| `service-digital.html` / `service-growth.html` / `service-catering.html` / `service-finance.html` / `service-office.html` | 五大板块页 |
| `service-{miniprogram,website,ai,geo,dianping,catering-system,douyin,weixin-order}.html` | 8 个服务详情页 |
| `cases.html` / `about.html` / `contact.html` / `news.html` / `privacy.html` | 支撑页面 |
| `news-*.html` | 6 篇干货资讯 |
| `llms.txt` / `sitemap.xml` / `robots.txt` | 面向 AI 搜索（GEO）与搜索引擎的配置文件 |

## 留资表单

全站 18 个带表单页面统一使用腾讯问卷入口：

- 填写链接：https://wj.qq.com/s2/29097147/mkk0
- 管理后台：https://wj.qq.com/edit?sid=29097147
- 官网采用原生卡片（按钮新窗口打开 + 手机扫码二维码 `images/survey-qr.png`），不依赖第三方 iframe，任何环境都能正常显示。

## 部署

- 仓库：`FengXiangTax/Tax-calculator20260518V4.0.5`（GitHub Pages，`main` 分支根目录）
- 自定义域名：`www.fengxiangld.com`（由根目录 `CNAME` 指定，勿删除）
- 推送 `main` 后 GitHub Pages 自动发布。
- 站点源文件由本地 `qifu/build.py`（配合 `qifu/detail_data.py`）生成，修改后重跑 `python3 build.py` 再同步到本仓库根目录。

## 上线前待办

- [ ] 补全 ICP 备案号
- [ ] 隐私政策法务定稿
- [ ] 接入百度统计
