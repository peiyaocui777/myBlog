---
title: 'ESA 预热完成后，静态资源怎么还会报 525'
description: '一次生产白屏的排查记录。单文件预热从 301 变成 200，已有缓存能跨入口复用，真正回源时却依然会超时。'
pubDate: 2026-12-01
tags: ['阿里云 ESA', 'CDN', '故障排查']
draft: true
---

11 月 29 日上午，一个后台页面打开只剩白屏。浏览器拿到了 HTML，进页面时才加载的 JavaScript 却有几条报 `522`、`525`。路由没能加载自己的模块，页面也就渲染不出来。源站在美国，用户从中国内地经阿里云 ESA 访问。

十天前，我在 ESA 控制台提交过一批静态文件预热。出问题的文件也在清单里。当时最想弄清的是，批量任务明明显示成功，浏览器怎么还会走到回源那一步。

## 一个文件预热了两次

翻源站日志，批量上传那天留下了一串 `cm-preload-agent` 的请求，Nginx 返回了 `301`。批量记录只能看到上传任务成功，手里的日志也只覆盖其中一部分文件。11 月 30 日，我挑了一个应用还在用的 JS，单独提交预热。

13:49，控制台显示预热失败，原因是源站返回 `301`。日志里，这个文件的预热请求有 99 条，全是跳转。直连同一台源站，HTTP 返回 `301` 并跳到 HTTPS，HTTPS 则直接给 `200`。ESA 预热默认不会继续跟随这个跳转。 [ESA 预热缓存](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/warm-up-cache/)

我在回源规则里先只匹配这个文件，把协议和端口显式设为 `HTTPS 443`，回源 Host 和 SNI 都指定为业务域名。13:52 再提交，同一个文件的预热变成「完成」，源站的 33 条预热请求都返回了 `200`。这条规则后来扩到应用的静态资源路径。

半小时不到，同一个文件经一个境内 ESA 入口返回 `200 HIT`，经另一个入口又碰到了 `522` 和 `525`。同期直连源站仍然可以拿到 `200`。失败响应里的 `proxy-status` 分别指向连接超时和 TLS 握手超时。 [ESA 522 说明](https://help.aliyun.com/zh/edge-security-acceleration/esa/support/522-error-origin-connection-timeout) · [ESA 525 说明](https://help.aliyun.com/zh/edge-security-acceleration/esa/support/525-error-ssl-handshake-failed)

## 边缘没缓存，还能去上层找

这个站点开了两层缓存。浏览器连到的边缘节点先查本地，本地没命中，再去区域缓存层找。如果上层有这个文件，第二个边缘节点也能拿到它。 [ESA 多级缓存](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/multi-level-cache)

<div class="esa-origin-flow">
  <div><span>入口 A</span><p>首次回源成功，上层缓存留下副本。</p></div>
  <div><span>入口 B</span><p>边缘本地未命中，从上层拿到同一份副本。</p></div>
</div>

这个顺序在日志里也对得上。一条带新查询参数的 URL 先从入口 A 成功回源。拿完全相同的 URL 改从入口 B 请求，`Via` 里能看到边缘未命中、区域缓存命中。Nginx 只有第一笔请求的记录。两个入口确实用到了同一份上层副本。

当时静态文件的缓存有效期是 30 天。这个时间从副本写入后才有意义。预热任务的公开详情也只给 URL、进度和任务状态。那几条 `525` 响应还带着 `BYPASS`，光看它没法判断上层有没有查过这份副本。 [预热任务字段](https://help.aliyun.com/zh/edge-security-acceleration/esa/api-esa-2024-09-10-describepreloadtasks) · [ESA 缓存响应头](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/default-cache-rule)

## 换一个缓存键再测

页面恢复以后，原始 URL 从两个入口访问都能 `HIT`。我想知道的是下一次发布，某个新文件第一次回源时会怎样。为了保留用户已经在用的缓存，两轮测试都选同一个小 JS，每次只换一个查询参数。这个站点按含查询参数的完整 URL 生成缓存键。 [ESA 缓存键](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/custom-cachekey)

这类请求可以用一条 curl 发出，下面用了示例域名、IP 和文件名。`--resolve` 固定入口，URL 里的域名照常用于 HTTPS。

```bash
curl --compressed -sS -D - -o /dev/null \
  --resolve 'app.example.com:443:203.0.113.10' \
  'https://app.example.com/assets/settings.js?probe=run-a01'
```

售后建议试「边缘缓存层 + 智能缓存层」。区域缓存层靠近用户侧，智能缓存层的节点则选在靠近源站的位置。切换窗口前后，两轮各从同样的两个境内入口发了三次请求。按 `Via` 看，第二轮的上层节点已经换了一组。成功的请求用参数去对 Nginx 日志，确认真的到了源站。 [ESA 多级缓存](https://help.aliyun.com/zh/edge-security-acceleration/esa/user-guide/multi-level-cache)

| 北京时间 | 6 次首次回源 |
| --- | --- |
| 15:31 · 区域缓存路径 | **1 次成功**，5 次 `525` |
| 15:47 · 切换后的路径 | **6 次成功** |

两次只隔了 16 分钟，每轮样本都很少。第二轮的首字节耗时仍在 0.36 到 4.15 秒之间。失败请求具体卡在哪一段，手里的日志没能定位到；但至少这次测到的六个新缓存键都拿到了源站响应。

## GA 的费用只算了一遍

售后还提了全球加速（GA）。思路是让需要回源的请求从 ESA 进 GA，再经 GA 的加速网络到美国源站。按中国内地接入、精品跨境、美国端私网接 ECS 估算，标准型按量实例开 30 天是 **98.64 元**。跨境传输是 **6.40 元/GB**，GA 处理数据量约 **0.386 元/GB**，入口公网费用另外按 CDT 额度结算。页面已经在 ESA 命中缓存时，这次下载不会走 GA。 [GA 按量付费](https://help.aliyun.com/zh/ga/pay-by-data-transfer-1/) · [CDT 公网定价](https://help.aliyun.com/zh/cdt/internet-data-transfers/)

拿能归到这套应用的约 11 天源站响应体估了一个量级，每月按 0.5–1 GB 做预算，约 102–106 元。日志按路径和来源页归类，又只有响应体字节数，这个数离一张实际账单还有段距离。

写到这里，GA 没有开通。下次发版我想再用两个入口测一次新 JS 的首次回源，看看这组结果能不能重复。
