# Changelog

## [0.3.25]

- libwebp version v1.6.0
- update optimized macOS's bundle

## [0.3.24]

- libwebp version v1.6.0
- add dummy tag for OpenUPM registration

## [0.3.23]

- libwebp version v1.6.0
- #84 Fix mip count computed from a byte size in CreateWebpTexture2D
- #86 Sign the UPM package on tag push

## [0.3.22]

- libwebp version v1.6.0
- rebuild libwebp for WebGL with emsdk '3.1.39'
  - ref
    - https://github.com/netpyoung/unity.webp/issues/82
    - https://github.com/netpyoung/prebuilt-libwebp/commit/61ed906ba0c7ddb3ab3542406cf9138f8ad4597c

## [0.3.21]

- libwebp version v1.6.0
- replace: old webp source(v1.2.2) with wasm(v1.6.0) for WebGL
- Downgrade ios assoc meta file version to solve #80
