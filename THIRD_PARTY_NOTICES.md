# 彼幕（Beam）第三方开源软件许可声明（Third-Party Notices）

本软件「彼幕 · Beam」仅集成宽松开源许可（Permissive Licenses）的第三方组件，不含任何 GPL / AGPL / FFmpeg 传染性依赖。以下列出所有集成组件的版权与许可信息：

| 组件名称 | 锁定版本 / Commit | 许可协议 | 项目主页 |
| :--- | :--- | :--- | :--- |
| **libsodium** | `1.0.20-RELEASE` (`9511c982fb1d`) | ISC License | https://libsodium.org |
| **Mbed TLS** (incl. `mbedtls-framework`) | `v3.6.2` (`107ea89daaef` / `94599c0e3b50`) | Apache-2.0 License | https://github.com/Mbed-TLS/mbedtls |
| **Opus** | `v1.5.2` (`ddbe48383984`) | BSD-3-Clause License | https://opus-codec.org |
| **Cisco OpenH264** | `v2.5.0` (`8c7008aeb633`) | BSD-2-Clause License | https://github.com/cisco/openh264 |
| **Microsoft WIL** | `7d59c30622ed` | MIT License | https://github.com/microsoft/wil |
| **nv-codec-headers** | `f2053071ea93` | MIT License | https://github.com/FFmpeg/nv-codec-headers |
| **rustls** (`beam-server`) | `0.23.x` | Apache-2.0 / ISC / MIT | https://github.com/rustls/rustls |
| **rustls-pki-types** (`beam-server`) | `1.10.x` | MIT / Apache-2.0 | https://github.com/rustls/pki-types |
| **ring** (`beam-server`) | `0.17.14` | ISC / OpenSSL / MIT | https://github.com/briansmith/ring |
| **rcgen** (`beam-server`) | `0.13.x` | MIT / Apache-2.0 | https://github.com/rustls/rcgen |
| **pem** (`beam-server`) | `3.0.6` | MIT | https://github.com/jcreekmore/pem-rs |

---

## 主要许可条款摘要

### ISC License (libsodium)
Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee is hereby granted, provided that the above copyright notice and this permission notice appear in all copies. THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE.

### BSD-3-Clause License (Opus)
Redistribution and use in source and binary forms, with or without modification, are permitted provided that redistributions of source code retain the copyright notice, list of conditions, and disclaimer; redistributions in binary form reproduce the above notice in documentation/materials; and neither the name of the Xiph.org Foundation nor contributors may be used to endorse products without prior written permission.

### BSD-2-Clause License (Cisco OpenH264)
Redistribution and use in source and binary forms, with or without modification, are permitted provided that the copyright notice, this list of conditions, and the following disclaimer are retained in source and binary distributions.

### MIT License (WIL, nv-codec-headers, Rust crates)
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, subject to inclusion of the copyright notice and permission notice.

### Apache License 2.0 (Mbed TLS, mbedtls-framework, rustls, rustls-pki-types, rcgen)
Licensed under the Apache License, Version 2.0 (Mbed TLS and its `mbedtls-framework` submodule are used under the Apache-2.0 option for non-Windows TLS 443 tunneling; Windows executables continue using native Schannel). You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0.
