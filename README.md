# 酒店服务中心三套模板 · uni-app Vue 3

从[手边酒店](https://www.shoubianjiudian.com/)多商户版的住客服务页抽出三套前端模板。一个组件接同一份行程和服务记录，换样式时保留刚提交的送物申请。示例用本地数据，下载后直接试。

[在线试用三套模板](https://www.shoubianjiudian.com/tool/hotel-service-center/)

<img src="cool.png" width="32%" alt="冷灰圆角"> <img src="soft.png" width="32%" alt="雅灰紧凑"> <img src="warm.png" width="32%" alt="暖白细框">

## 跑一遍

用 HBuilderX 导入含 manifest.json 的目录，运行到浏览器。想试微信小程序时，先在 manifest 里填自己的 AppID，再运行到微信开发者工具。

1. 选「在住」，在 1208 房点「客房送物」，选毛巾，模拟提交、接单，关闭弹窗。
2. 切到「暖白细框」，进度仍是「毛巾 × 1 · 处理中」。点进度模拟完成。
3. 切到「待入住」，试着预约打扫。页面会提示选择已入住的行程。切回在住可选打扫时段，按「重置」恢复最初的矿泉水记录。

## 放进自己的项目

复制 `components/shoubian-service/shoubian-service.vue` 到同名目录，沿用 uni-app 默认 easycom。打开 `pages/index/index.vue` 看完整数据。保留一个固定样式时，直接将 config.theme 设为 `cool` 冷灰圆角、`soft` 雅灰紧凑或 `warm` 暖白细框。

```vue
<shoubian-service :config="config" :stay="stay" :count="1"
  :progress="progress" :nav-height="10" guest="林先生"
  @entry="handleEntry" @action="open" />
```

- `config.blocks` 决定板块和顺序，`service_items` 列出入口。两者都要设 `enabled: true`。用入口 key 组成 `quick` 和 `featured`，分别放在房卡和推荐区。
- `stay` 无订单传 null。示例用 status 1 表示待入住、2 表示在住，assigned_rooms 为已分配房间数。count 大于 1 时可切换行程。
- `progress` 传当前行程最新一条记录，如 `{name:'客房送物',content:'毛巾 × 1',status:'处理中'}`。换订单先清空旧记录，再按新订单取数。
- `entry` 返回服务对象，按 item.key 分发，比如 delivery 和 cleaning。`action` 返回 contact、orders、prestay 或 progress，由外层处理。

## 使用范围

送物和打扫仅在内存里模拟，刷新后复原。门锁、前台电话等入口只展示说明。实际接入时由服务端核验住客、订单、门店及房间权限。没有商业后台、真实接口或派单服务。

H5 在 Chrome 试过，微信小程序已编译，未做真机测试。MIT 许可只覆盖本包提供的独立组件与示例，见 LICENSE。
