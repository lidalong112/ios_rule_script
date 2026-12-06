#  iRingo: 🌤 WeatherKit（镜像）

解锁并增强 iOS 自带「天气」App 的模块：解锁全部天气功能，并可替换 / 补全空气质量、下一小时降水、天气预警等数据（数据源可选彩云天气、和风天气等）。

- **原作者**：VirgilClyne、WordlessEcho、001、hhh2210（iRingo / NSRingo 团队）
- **原项目**：https://github.com/NSRingo/WeatherKit
- **使用指南**：https://NSRingo.github.io/guide/Weather/weather-kit
- **本仓库版本**：v4.0.0-beta5（2026-12-06），脚本文件托管在原项目 GitHub Releases，本目录仅镜像模块文件本身，不做修改、不自动同步上游版本。

## 安装

Surge → 模块 → 安装新模块，粘贴：

```
https://raw.githubusercontent.com/lidalong112/ios_rule_script/master/script/weather-kit/iRingo.WeatherKit.sgmodule
```

## 配置

模块参数里可填三家 API 的 Token（默认空）：

- `API.ColorfulClouds.Token`：彩云天气 Token（天气、降水、污染物数据源）
- `API.QWeather.Token` / `API.QWeather.Host`：和风天气 Token 与主机
- `API.WAQI.Token`：WAQI Token（填了会启用 WAQI 高级 API）

也可以通过模块里给的 BoxJS 页面（http://boxjs.com/#/app/iRingo.WeatherKit ）配置。没填 Token 的数据源不会生效，其余功能正常。

## 内容概览

- Rule 4 条（拦截天气分析上报、按 ASN 拦截 Apple QUIC 等）
- Script 6 条（WeatherKit availability / airQualityScale / weatherAlerts / v2 / v3 接口处理）
- MITM：`weatherkit.apple.com`
