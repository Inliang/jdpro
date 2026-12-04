# jdpro 修复说明（2026-12-04）

> 参照上游仓库 **shufflewzc/faker3**（最后推送 2026-11-12）对 Inliang/jdpro 做同步修复。
> 本地实测环境：Windows 10 + Node.js v22.12.0，全部脚本以假 Cookie 实跑验证。

## 一、本次修复内容

| 类别 | 内容 |
|---|---|
| 依赖补齐 | 新增 `http-cookie-agent`、`crc` 两项依赖；`npm install` 后 27 项依赖全部可解析 |
| 缺失模块 | 补齐 `utils/smashUtils.js`、`utils/baseCookie.js`、`utils/baseUtils.js`、`utils/jsToken.js`、`utils/rs_config.js` |
| 脚本更新 | `jd_CheckCK.js`、`jd_hdyxzd.js` 替换为上游最新版 |
| 脚本新增 | 14 个有效脚本（见下表） |
| 工程配置 | 新增 `.gitignore`，排除 `node_modules/`、`BeanCache/`、日志与 `.env` |

## 二、新增脚本清单

| 脚本 | 用途 |
|---|---|
| `jd_XinFarm_water.js` | 新东东农场浇水（替代已下线的旧农场 `jd_fruit_new.js`） |
| `jd_XinFarm_draw.js` | 新东东农场抽奖 |
| `jd_plantBean_friend.js` | 种豆得豆好友互动（配合 `jd_plantBean.js`） |
| `jd_clean_coupon.js` | 清理失效优惠券 |
| `jd_bean_home.js` | 京豆主页任务 |
| `jd_daka_bean.js` | 每日打卡领豆 |
| `jd_jxfl.js` | 京喜福利社 |
| `jd_mall.js` | 京东商城任务合集 |
| `jd_sx_draw.js` / `jd_sx_help.js` | 省钱月卡抽奖 / 助力 |
| `jd_superRedBagDraw.js` | 超级红包抽奖 |
| `jd_xqmh.js` | 小魔盒任务 |
| `jd_try.js` | 京东试用申请 |
| `jd_autock.js` | Cookie 自动检查更新 |

## 三、实测结论

- **69 个脚本全部可正常启动**，零 `MODULE_NOT_FOUND`、零语法错误、零运行时崩溃。
- 26 个脚本在无效 Cookie 下会明确报 `CK已失效`，属正常鉴权反馈，换上有效 Cookie 即可执行。
- `jd_bean_change.js` 单次运行约 50 秒属正常（内含 30s+10s 接口重试等待），不是卡死。
- `JDJRValidator_Pure.js` 依赖 `canvas`，当前无任何脚本引用它；如需启用需自行 `npm i canvas`（Windows 需编译环境）。

## 四、Cookie 抓取（关键）

脚本内置提示已明确：**mck 已无法使用，必须使用手机 APP 抓取的 appck**。

| 来源 | 状态 |
|---|---|
| 手机京东 APP（appck） | 可用 |
| 网页端 / 微信小程序 / 电脑端（mck） | 已失效，几乎所有脚本会直接报 CK 失效 |

抓取方式：手机京东 APP → 我的 → 任意活动页 → 抓包工具（如 Stream）复制 `pt_key=xxx; pt_pin=xxx;` 完整 Cookie。

## 五、已失效、不必再跑的脚本

以下脚本对应活动在京东侧已关闭，上游 Faker3 亦已删除，代码层无法修复：

东东农场旧版 `jd_fruit_new.js`、`jd_farmnew_ck_help.js`、`jd_farmnew_code_help.js`、`jd_newfarmlottery.js`；
种豆得豆旧版 `jd_plantBean.js`、`jd_plantBean_help.js`；
`jd_water_new.js`、`jd_fish_help.js`、`jd_joypark_task.js`、`jd_joypark_leave.js`、
`jd_pkabeans.js`、`jd_wwmanor_merge.js`、`jd_delLjq.js`、`jd_rmvcart.js`、`jd_unsubscribe.js`。

其中农场请改用 `jd_XinFarm_water.js` + `jd_XinFarm_draw.js`，种豆请配 `jd_plantBean_friend.js`。

## 六、部署步骤（青龙面板）

```bash
# 1. 拉取仓库
ql repo https://github.com/Inliang/jdpro.git "jd_|jx_" "backUp|icon" "^jd[^_]|USER|utils|function|sendNotify"

# 2. 安装依赖（进入脚本目录）
npm install

# 3. 配置环境变量
#    JD_COOKIE = pt_key=xxx;pt_pin=xxx;

# 4. 复制通知模块到青龙 deps，避免被内置版本覆盖
cp sendNotify.js /ql/data/deps/
```

`http-cookie-agent`、`crc` 为本次新增依赖，若此前已拉过仓库需手动重装一次依赖。
