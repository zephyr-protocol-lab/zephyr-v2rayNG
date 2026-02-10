# v2rayNG (ZEPHYR Fork)

基于 [2dust/v2rayNG](https://github.com/2dust/v2rayNG) 的 fork，集成 ZEPHYR 协议。

## GitHub

- 上游: `https://github.com/2dust/v2rayNG` (origin)
- Fork: `https://github.com/lai3d/zephyr-v2rayNG` (zephyr)

## 关键修改

### AndroidLibXrayLite 子模块

指向自定义 fork [lai3d/zephyr-AndroidLibXrayLite](https://github.com/lai3d/zephyr-AndroidLibXrayLite)。

`.gitmodules`:
```
[submodule "AndroidLibXrayLite"]
    path = AndroidLibXrayLite
    url = https://github.com/lai3d/zephyr-AndroidLibXrayLite
```

`AndroidLibXrayLite/go.mod` 中的关键替换:
```go
replace github.com/xtls/xray-core => github.com/lai3d/zephyr-xray-core v0.0.0-20260130045821-f27c4a0975dc
```

## 构建

```bash
# 构建 Go mobile 库
cd AndroidLibXrayLite
gomobile bind -v -androidapi=21 -javapkg=libv2ray \
  -tags='with_gvisor,with_quic,with_wireguard,with_ech,with_utls,with_clash_api,with_acme' \
  -trimpath -ldflags='-s -w' ./

# 构建 APK
cd ../V2rayNG
./gradlew assembleDebug
```

## 环境

- Go: 1.25.x
- gomobile: latest (`go install golang.org/x/mobile/cmd/gomobile@latest`)
- `GOPRIVATE=github.com/lai3d/*`
