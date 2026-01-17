# 📶 WiFi 管理工具使用指南

## 🚀 快速开始

### 三个核心命令

1. **`wifion`** - 一键开启 WiFi 并自动连接
2. **`wifioff`** - 一键关闭 WiFi
3. **`wifi`** - WiFi 管理主命令

---

## 📖 详细用法

### 1. 开启 WiFi 并自动连接

```bash
wifion
```

**功能：**
- 开启 WiFi 无线网卡
- 扫描附近可用的 WiFi
- 自动尝试连接已保存的 WiFi（按优先级）
- 如果找到可连接的 WiFi，自动登录

**示例输出：**
```
🔍 正在开启 WiFi 并搜索可用网络...
📡 扫描附近的 WiFi...
🔐 尝试连接已保存的 WiFi...
  找到: zgc-dorm (BJZGCA-Dorm)
✓ 成功连接到 'zgc-dorm' (BJZGCA-Dorm)
```

---

### 2. 关闭 WiFi

```bash
wifioff
```

**功能：**
- 关闭 WiFi 无线网卡
- 断开所有 WiFi 连接

---

### 3. WiFi 管理命令

#### 3.1 保存普通 WiFi（WPA/WPA2）

```bash
wifi login <wifi名称> <密码>
```

**示例：**
```bash
wifi login home-wifi mypassword123
wifi login coffee-shop password456
```

执行后会提示输入实际的 SSID（WiFi 网络名称）。

**注意：**
- `<wifi名称>` 是你自己定义的简短名称（方便记忆）
- 实际的 SSID 会在命令执行时提示输入
- **覆盖式写法**：如果同名 WiFi 已存在，会覆盖旧配置

---

#### 3.2 保存企业 WiFi（需要用户名）

```bash
wifi login -u <wifi名称> <用户名> <密码>
```

**示例：**
```bash
wifi login -u company-wifi john.doe@company.com mypassword
wifi login -u zgc-dorm 251204036 yangyi159
```

执行后会提示输入实际的 SSID。

**适用场景：**
- 校园网（需要学号/工号）
- 企业网络（需要域账号）
- 802.1X 认证的网络

---

#### 3.3 连接到已保存的 WiFi

```bash
wifi connect <wifi名称>
```

**示例：**
```bash
wifi connect home-wifi
wifi connect zgc-dorm
```

---

#### 3.4 查看已保存的 WiFi

```bash
wifi list
```

**示例输出：**
```
已保存的 WiFi:
----------------------------------------
  zgc-dorm - BJZGCA-Dorm [企业]
  redian - nmhjklnm [普通]
```

---

#### 3.5 扫描附近的 WiFi

```bash
wifi scan
```

显示所有可用的 WiFi 网络及信号强度。

---

#### 3.6 查看 WiFi 状态

```bash
wifi status
```

显示当前 WiFi 连接状态和网卡信息。

---

#### 3.7 查看帮助

```bash
wifi -h
wifi --help
wifi help
```

---

## 📝 使用场景示例

### 场景 1：第一次使用，添加家里的 WiFi

```bash
# 1. 保存 WiFi 信息
wifi login home-wifi mypassword123
# 提示输入 SSID 时输入：MyHomeNetwork

# 2. 连接
wifi connect home-wifi

# 或者直接用 wifion 自动连接
wifion
```

---

### 场景 2：添加校园网（企业 WiFi）

```bash
# 保存校园网信息
wifi login -u school-wifi 2024001234 mypassword
# 提示输入 SSID 时输入：Campus-WiFi

# 连接
wifi connect school-wifi
```

---

### 场景 3：更新 WiFi 密码（覆盖旧配置）

```bash
# 密码改了，重新保存（会覆盖旧的）
wifi login home-wifi new_password_456
# 提示输入 SSID 时输入：MyHomeNetwork

# 重新连接
wifi connect home-wifi
```

---

### 场景 4：每天使用

```bash
# 早上开机，一键连接
wifion

# 晚上睡觉前，关闭 WiFi 省电
wifioff
```

---

## 🎯 当前已保存的 WiFi

运行 `wifi list` 查看：

```bash
wifi list
```

当前已保存：
- **zgc-dorm** - BJZGCA-Dorm [企业]
- **redian** - nmhjklnm [普通]

---

## 💡 提示

1. **覆盖式保存**：使用 `wifi login` 保存同名 WiFi 会覆盖旧配置
2. **自动连接**：`wifion` 会按保存顺序尝试连接
3. **简短命名**：WiFi 名称建议用简短易记的名字
4. **安全性**：密码保存在 `~/.wifi_credentials` 文件中，请妥善保管

---

## 📁 配置文件位置

- WiFi 凭证：`~/.wifi_credentials`
- 命令脚本：`~/.local/bin/wifi`, `~/.local/bin/wifion`, `~/.local/bin/wifioff`

---

**现在就试试 `wifion` 吧！** 🚀
