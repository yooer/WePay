# 🚀 WeChat API Hub (Payment Edition)

> **极简、安全、高性能的微信支付接口集成网关**

WeChat API Hub 是一款专为企业级支付场景设计的自动化网关。通过深度模拟微信原生协议，本系统为您提供稳定、极速的个人收款、订单监控及自动化账单处理方案。

---

![WeChat API Hub Homepage](./homepage.png)
*(系统首页概览)*

---

## 🛠️ 模块化功能预览

| 系统管理 (Setting) | 接口文档 (Doc) | SDK 集成 (SDK) |
| :---: | :---: | :---: |
| ![Settings](./setting.png) | ![Documentation](./doc.png) | ![SDK](./sdk.png) |

---

## 💰 支付核心功能 (Payment Features)

本系统的核心在于提供一套完整的、零门槛的微信支付自动化链路：

- **⚡ 自动化签名生成**: 内置全套签名算法，无需开发者研究底层加密细节，支持一键生成支付所需的各类安全签名。
- **📸 实时码/个人码支持**: 支持动态生成收款二维码及个人收款码解析，适配多种快捷收款场景。
- **📊 实时订单回调 (Webhook)**: 基于高性能 WebSocket 技术，实现订单状态的毫秒级推送。配套实时看板，所有流水一目了然。
- **📁 多语言 SDK 支持**: 提供标准的 PHP/Python 等主流语言 SDK，包含详尽的 Demo 示例，助力业务快速上线。
- **🛠️ 调试仿真工具**: 提供完善的接口模拟调试工具，在正式环境部署前即可完成整套逻辑校验。

---

## 🧬 微信协议架构 (Underlying Protocol)

为了确保系统的长期稳定性与极高的仿真度，我们对微信底层协议进行了深度重构：

- **核心内核**: 采用高性能 C++ 原生协议库，支持微信 v0.8+ 核心逻辑，具备极高的执行效率。
- **加密安全**: 深度集成 **MMTLS** 加密层，完全模拟官方客户端的握手过程与数据加密逻辑。
- **高仿环境**: 支持多端设备模拟（如 iPad、Windows、Mac 及苹果/安卓设备），确保请求链路与真实客户端保持高度一致。
- **长连接机制**: 内置自动心跳与自动二次登录逻辑，确保在复杂网络环境下的长连接稳定性，规避频繁掉线风险。

---

## 🚀 部署与运行 (Deployment)

交付形式为高性能原生二进制文件（`WePay` 或 `WePay.exe`）。

### 1. 运行环境
- **操作系统**: Linux (Ubuntu 18.04+) 或 Windows 10/11 / Server
- **基础依赖**: Redis (用于持久化会话与连接状态维护)

### 2. 启动方式
- **Windows**: 直接运行 `WePay.exe`。
- **Linux**: 执行 `chmod +x WePay && ./WePay`。
- **访问入口**: 默认通过浏览器访问 `http://localhost:4567` 进入控制中心。

---

## 📖 支付模块 API 指南 (Payment API Guide)

本指南旨在帮助开发者快速、安全地集成 WeChat API Hub 的支付功能。

### 1. 🛡️ 安全准则与风控优先级 (Guidelines)

> [!CAUTION]
> **风险控制（极重要）**：
> - **金额限制**：为了保障收款账号安全，建议单笔收款金额控制在 **200 元人民币以下**。
> - **多账号轮询**：系统支持绑定多个微信账号进行收款，强烈建议使用多账号分摊流水压力，规避风控。
> - **在线状态**：收款账号 **必须保持协议在线状态** 方可正常处理订单监控与回调。
> - **协议推荐**：强烈推荐使用 **iPad 协议** 登录以获得最高级别的连接稳定性。
> - **IP 稳定性**：尽量使用常用/固定 IP 登录，且归属地建议 **禁止跨省**，异地登录极易触发账号封禁。
> - **设备指纹**：登录时务必携带 **62数据或设备令牌**。对于多次扫码登录，务必保持 `DeviceID` 和 `DeviceName` 参数的一致性（第一次可随机生成，之后需固定）。
>     - *提示*：初次登录成功后，相关设备参数会存储在 **Redis 数据库** 中，请务必查询并妥善保存，以便在后续登录时复用，避免被判定为新设备。
> - **登录频率**：严禁短时间内频繁重复执行协议登录，保持持续在线是规避风控的最佳策略。
> - **新号养号**：新账号建议在纯净的 IP 环境下 **持续在线挂机一段时间** 再开始业务。

### 2. 🔐 签名算法 (Signature Logic)

所有涉及资金变动的请求均需经过 MD5 签名校验。

**生成步骤**：
1.  **参数排序**：将所有请求参数（不含 `sign` 和 `hash`）按参数名 ASCII 码从小到大排序（字典序）。
2.  **拼接字符串**：将排序后的参数按 `key=value` 的格式拼接，各参数间用 `&` 连接。
3.  **附加密钥**：在拼接好的字符串尾部直接附加您的 `paykey`。
4.  **计算 MD5**：对最终字符串计算 MD5 值，并转化为**小写**。

---

### 3. 💻 PHP 集成示例 (Code Sample)

![SDK Integration Center](./sdk.png)
*(可视化 SDK 集成中心提供多语言下载与示例)*

```php
<?php
/**
 * 支付接口集成示例
 */
class WeChatPayClient {
    private $apiUrl = "http://your-server-ip:4567";
    private $payKey = "YOUR_SECURE_KEY"; // 与 app.conf 中的 paykey 一致

    // 生成签名
    private function generateSign($params) {
        ksort($params);
        $string = "";
        foreach ($params as $key => $value) {
            if ($key == "sign" || $key == "hash" || $value === "" || $value === null) continue;
            $string .= ($string ? "&" : "") . $key . "=" . $value;
        }
        return md5($string . $this->payKey);
    }

    // 创建订单
    public function createOrder($moneyCents, $outTradeNo) {
        $params = [
            "money" => $moneyCents,
            "out_trade_no" => $outTradeNo
        ];
        $params['sign'] = $this->generateSign($params);

        $ch = curl_init($this->apiUrl . "/api/pay/create");
        curl_setopt($ch, CURLOPT_POST, 1);
        curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query($params));
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        $response = curl_exec($ch);
        curl_close($ch);
        return json_decode($response, true);
    }
}

// 使用范例：创建 1.00 元的订单
$client = new WeChatPayClient();
$result = $client->createOrder(100, "ORDER_2024_001");
print_r($result);
```

---

### 4. 🛰️ 核心 API 参考

![API Documentation](./doc.png)

#### A. 创建收款订单

- **URL**: `POST /api/pay/create`
- **参数**:
    | 参数名 | 类型 | 必填 | 说明 |
    | :--- | :--- | :--- | :--- |
    | `money` | String | 是 | 金额，单位：**分**（例如 100 代表 1元） |
    | `out_trade_no` | String | 否 | 您的业务系统订单号，需保持唯一 |
    | `sign` | String | 是 | 请求签名 |

#### B. 订单状态查询
- **URL**: `POST /api/pay/query`
- **Content-Type**: `application/json`
- **参数**:
    | 参数名 | 类型 | 必填 | 说明 |
    | :--- | :--- | :--- | :--- |
    | `id` | String | 是 | 系统内部订单 ID (`order_id`) |
    | `sign` | String | 是 | 签名（计算方法一致） |

---

### 5. 🔔 异步回调通知 (Webhook)

当支付成功后，Hub 会向您配置的 `paycallbackurl` 发送 POST 请求。

**Payload 结构**:
```json
{
    "order_id": "内部ID",
    "out_trade_no": "您的业务ID",
    "amount": 100,
    "trade_no": "微信流水号",
    "pay_time": 1712345678,
    "hash": "回调签名"
}
```
> [!TIP]
> **回调校验**：服务端收到回调后，应对 Data 中的字段进行同样的签名计算，并与 `hash` 字段比对，确保通知来源于 Hub 且未被篡改。

---

### 6. ❌ 错误对照表

| 错误码 | 含义 | 建议 |
| :--- | :--- | :--- |
| `0` | 成功 | - |
| `1001` | 参数缺失/非法 | 检查 money 是否为正整数（分） |
| `1004` | 业务单号重复 | 请更换唯一的 out_trade_no |
| `5001` | 签名(sign)错误 | 检查 paykey 是否匹配，参数是否排序 |
| `4003` | 系统未授权 | 请检查机器指纹是否已激活 |

---
*Next Generation WeChat Payment Console. Powered by Go & C++.*
