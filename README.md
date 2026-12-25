# campusmarket# 校园集市（CampusMarket）

移动应用开发技术课程项目。一个可以在校园里发布、买卖闲置物品的 Android App。

## 功能

- **账号**：注册、登录、记住账号密码、退出登录；会话保存在 SharedPreferences，下次打开保持登录
- **商品**：首页商品列表、按分类筛选、按名称搜索、商品详情
- **发布**：填写商品名称、价格、成色、分类、描述，可选一张封面图（自动压缩后保存）；支持编辑、下架/上架、删除
- **购物车**：加入购物车、修改数量、删除、显示合计；已下架/已售出的商品会标记为失效
- **订单**：填写收货人和地址（可以从系统通讯录选联系人），提交订单后生成订单快照；支持订单列表、付款、取消、查看明细
- **我的**：我的发布、我的订单、设置
- **设置和版权**：隐藏已售出商品、开启公告同步服务、修改公告地址；版权说明页
- **集市公告**：后台 Service 定时拉取公告 JSON，有新公告时通知栏提示，首页显示公告条

## 用到的技术

- Activity 与 Intent（页面跳转、结果回传），RecyclerView、ListView 和自定义 Adapter
- SQLite 5 张表：user、product、cart、orders、order_item，含主外键
- 自定义 ContentProvider（CampusProvider）对外提供商品数据，支持集合/单项 URI 和 ?q= 搜索
- ContentObserver + notifyChange + 广播：商品变化后列表自动刷新
- Started Service + HttpURLConnection + JSON 解析：后台定时拉取公告
- SharedPreferences（登录状态、设置）、WebView（版权说明）、运行时权限（通讯录、通知）
- 图片选择后按尺寸采样压缩为 JPEG，列表用 LruCache 异步加载
- 订单明细保存下单时的商品名和价格快照

## 如何运行

1. 用 Android Studio 打开本目录（或解压工程压缩包后打开）
2. 等 Gradle 同步完成，选择模拟器/真机，运行 `app`
3. 演示账号：`zhangsan / 123456`、`lisi / 123456`，也可自行注册

环境：JDK 17，Gradle 9.5，AGP 9.3.0，compileSdk 37，minSdk 24。

公告功能默认请求 `http://10.0.2.2:8765/announcements.json`（模拟器访问电脑本机）。演示网络公告时可在 `server` 目录运行 `python -m http.server 8765`；没有网络时公告页会显示本地示例。

## 目录

app/src/main/java/com/example/campusmarket/
├── MainActivity.java、ProductDetailActivity.java、PublishActivity.java
├── CartActivity.java、CheckoutActivity.java、OrderListActivity.java
├── LoginActivity.java、RegisterActivity.java、SplashActivity.java
├── MineActivity.java、SettingsActivity.java、CopyrightActivity.java
├── ContactsActivity.java、AnnouncementActivity.java
├── adapter/   页面列表适配器
├── db/        数据库帮助类和 DAO
├── model/     数据实体
├── provider/  ContentProvider 和常量
├── service/   公告后台服务
└── util/      偏好设置、图片、通讯录、网络等工具类
