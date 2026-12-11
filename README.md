# 数据信息管理系统

一个**纯前端、零依赖、单文件**的本地数据信息管理系统。所有数据保存在浏览器的 `localStorage` 中，刷新页面不丢失，不需要后端、数据库或服务器。

> 在线访问：[GitHub Pages](https://dxiangwiki.github.io/data-manager/) · [Netlify](https://dxiang-data-manager.netlify.app)

---

## 功能特性

- **数据录入**：名称、用途说明、数据类型、值，四项即可完成一条记录
- **普通版 / 专业版双模式**，右上角一键切换，选择会被记住
- **类型校验**：数字、布尔、JSON、日期在保存前自动校验格式
- **重名拦截**：同名记录不可重复创建
- **列表管理**：搜索、编辑、删除、清空全部
- **导出备份**：一键把所有记录导出为 JSON 文件
- **响应式布局**：桌面双栏，窄屏自动堆叠为单栏

## 两种模式

| | 普通版 | 专业版 |
| --- | --- | --- |
| 面向人群 | 普通用户 | 开发者 / 技术人员 |
| 字段叫法 | 名称、补充说明、类型、内容 | 数据名称（键名）、用途说明、数据类型、值 |
| 可选类型 | 文字、数字、是/否、日期 | String、Number、Boolean、JSON、Date |
| 表格展示 | 「自定义」等日常说法 | 显示技术类型标签与等宽字体值 |

两种模式共用同一份数据，切换不会丢失记录；在普通版下，专业版专属的 JSON 类型会以「自定义」形式呈现。

## 数据结构

每条记录的结构如下：

```json
{
  "id": "lq3k9f2a1b",
  "name": "userTheme",
  "desc": "用户主题偏好",
  "type": "string",
  "value": "dark",
  "createdAt": 1796957900000,
  "updatedAt": 1796957900000
}
```

`type` 可选值：`string`、`number`、`boolean`、`json`、`date`。

## localStorage 键名

| 键名 | 用途 |
| --- | --- |
| `dm_records_v1` | 全部数据记录的 JSON 数组 |
| `dm_mode_v1` | 当前模式，`simple` 或 `pro` |

## 本地运行

无需构建，双击 `index.html` 即可打开。建议用本地服务器运行，以获得最稳定的 `localStorage` 行为：

```bash
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 部署

- **GitHub Pages**：推送到 `main` 分支，仓库 Settings → Pages 选择 `main` / `/root`，地址为 `https://dxiangwiki.github.io/data-manager/`
- **Netlify**：把 `index.html` 拖到 [Netlify Drop](https://app.netlify.com/drop)，领取站点即可

## 更新方式

修改 `index.html` 后重新提交推送，GitHub Pages 会自动重新构建；Netlify 在项目 Deploys 页面重新拖入文件即可。

## 注意事项

- 数据只存在**当前浏览器**里，换设备、换浏览器、清除站点数据后不可恢复，重要数据请用「导出备份」保存
- 每个浏览器的 `localStorage` 容量约 5 MB，不适合存放大文本或文件
- 按域名隔离：GitHub Pages 与 Netlify 两个地址的数据**互不相通**
- 无登录、无权限体系，任何能打开页面的人都能看到并修改该浏览器内的数据

## 技术说明

单文件 HTML，内联 CSS 与原生 JavaScript，无框架、无构建工具、无外部依赖。