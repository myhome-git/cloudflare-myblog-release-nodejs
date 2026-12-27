# Cloudflare 三个值申请步骤

> `APP_CONFIG.backup` 里 `apiToken` / `accountId` / `databaseId` 的获取方法，全程在 Cloudflare 网页完成。

---

这三个值都属于 `APP_CONFIG` 的 `backup` 段（仅「数据库备份」功能需要），全程在 Cloudflare 网页完成。前置条件是 D1 数据库 `db_myblog` 已按部署手册第 1 步建好。

## 一、`databaseId`（D1 数据库 UUID）

1. Cloudflare 面板 → **存储和数据库** → **D1 数据库** → 点进 `db_myblog`
2. 在概览页找到 **数据库 ID**（形如 `da773828-46b4-…`），点复制

> 这就是部署手册第 1 步让你记下的那个值。若已删掉页面，可在 Worker 的 **设置 → 绑定** 里看 `D1_DATABASE` 绑定指向的库再点进去。

## 二、`accountId`（Cloudflare 账户 ID）

三种方式任选其一：

- **方式 A（推荐）**：面板 → **Workers & Pages** → 右侧 **Account Details** 区 → **Account ID** → 点击复制
- **方式 B**：登录后进入账户主页，看浏览器地址栏 `dash.cloudflare.com/` 后面那串 32 位十六进制字符，就是账户 ID
- **方式 C**：任意一个托管的域名 → **Overview（概述）** 页 → 右侧 **API** 区 → **Account ID**

> ⚠️ 方式 C 同区域还有 **Zone ID**，别复制错了。另：`backup.accountId` 与独立变量 `R2_ACCOUNT_ID` 填的是**同一个**账户 ID，填一次即可复用。

## 三、`apiToken`（API 令牌，需 D1 编辑权限）

1. 右上角头像 → **My Profile（我的个人资料）** → **API Tokens** → **Create Token**
2. 选择 **Create Custom Token（自定义令牌）** → **Get started**
3. Token name 填一个便于识别的名字，如 `myblog-d1-backup`
4. **Permissions** → **Add permission** → 资源类型选 **Account** → 选 **D1** → 权限选 **Edit**
5. **Account Resources** → 选你这个账户（或 All accounts）
6. （可选）设置 **Token expiration** 过期时间与 **Client IP Address Filtering** IP 白名单收紧权限
7. **Continue to summary** → 核对无误 → **Create Token**
8. 复制生成的令牌（新版以 `cfut_` 开头）——**只显示这一次**，立刻粘贴进 `APP_CONFIG`，别提交进仓库

可选验证（返回 `status: active` 即有效）：

```bash
curl "https://api.cloudflare.com/client/v4/user/tokens/verify" \
  -H "Authorization: Bearer 你的令牌"
```

## 填回后的检查

```json
"backup": {
  "apiToken": "cfut_...",
  "accountId": "32位账户ID",
  "databaseId": "da773828-...",
  "maxPolls": 30,
  "intervalMs": 2000
}
```

保存变量后，**缺任一项**时 `POST /api/admin/database` 会报「未配置数据库导出配置」；补齐即可。另外提醒：备份走官方 D1 导出接口，**导出期间该库会阻塞其他查询**，建议避开访问高峰。
