<template>
  <view class="service-design" :class="themeClass" :style="colors.style">
    <view class="hero-zone" :style="heroStyle">
      <view class="hero-orb hero-orb-1"></view>
      <view class="hero-orb hero-orb-2"></view>
      <view class="hero-top-row">
        <view class="hero-copy">
          <view class="hero-badge">
            <view class="hero-badge-dot"></view>
            <text>{{ config.brand_label || config.theme_label || themeCopy[0] }}</text>
          </view>
          <view class="hero-title">{{ config.main_title || greeting }}</view>
          <view class="hero-sub">{{ config.sub_title || themeCopy[1] }}</view>
        </view>
        <view
          v-if="config.show_contact !== false"
          class="concierge-pill"
          @click.stop="action('contact', 'header')"
        >
          <view class="concierge-ic"><image class="phone-icon" :src="contactIcon" mode="aspectFit" /></view>
          <view class="concierge-copy">
            <text class="s-strong">{{ config.contact_title }}</text>
            <text class="s-span">{{ config.contact_subtitle }}</text>
          </view>
        </view>
      </view>
    </view>
    <view class="main-body">
      <view v-for="block in visibleBlocks" :key="block.key">
        <template v-if="block.key === 'stay'">
          <view v-if="inHouse" class="stay-hero-card">
            <view class="stay-top">
              <view class="stay-hotel">
                <view class="stay-live-dot"></view>
                <text class="stay-hotel-name">{{ stay.store_name }}</text>
              </view>
              <view v-if="count > 1" class="stay-switch-pill" @click.stop="action('orders', 'stay')">
                切换订单 ({{ count }})
              </view>
            </view>
            <view class="stay-room-hero">
              <view class="stay-room-left">
                <view class="stay-room-type">{{ stay.roomname }}</view>
                <view class="stay-date-meta">
                  <text>预计 {{ checkout }} 离店</text>
                  <text class="stay-date-tag">在住中</text>
                </view>
              </view>
              <view class="room-number-plate">
                <text class="s-span">房号</text>
                <text class="s-strong">{{ roomNo }}</text>
              </view>
            </view>
            <view v-if="quickItems.length" class="stay-quick-grid">
              <view
                v-for="item in quickItems"
                :key="item.key"
                class="stay-quick-item"
                @click.stop="entry(item)"
              >
                <view class="stay-quick-ic">
                  <image class="quick-icon" :src="item.displayIcon" mode="aspectFit" />
                </view>
                <text class="s-span">{{ item.quick_label || item.name }}</text>
              </view>
            </view>
          </view>
          <view v-else class="prestay-card">
            <view class="prestay-copy">
              <text class="s-strong">{{ block.title }}</text>
              <text class="s-span">{{ block.subtitle }}</text>
            </view>
            <view class="prestay-cta" @click.stop="action('prestay', 'stay')">
              {{ count ? '查看行程' : '去订房' }}
            </view>
            <view v-if="count > 1" class="stay-switch-pill" @click.stop="action('orders', 'stay')">切换</view>
          </view>
        </template>
        <view
          v-else-if="block.key === 'progress' && progress"
          class="live-progress-bar"
          @click.stop="action('progress', 'progress')"
        >
          <view class="live-progress-left">
            <view class="live-pulse"></view>
            <text class="live-progress-text">
              {{ progress.name }} · {{ progress.content }} · {{ progress.status }}
            </text>
          </view>
          <text class="live-progress-more">{{ block.subtitle }} ›</text>
        </view>
        <view v-else-if="block.key === 'tabs'" class="stage-tabs">
          <view
            v-for="tab in tabs"
            :key="tab.key"
            class="stage-tab"
            :class="tab.activeClass"
            @click.stop="setStage(tab.key)"
          >
            {{ tab.title }}
          </view>
        </view>
        <view v-else-if="block.key === 'featured' && featuredItems.length" class="featured-pair">
          <view
            v-for="item in featuredItems"
            :key="item.key"
            class="featured-card"
            :class="item.featureClass"
            @click.stop="entry(item)"
          >
            <text v-if="item.tag" class="featured-tag">{{ item.tag }}</text>
            <view class="featured-title">
              <text>{{ item.name }}</text>
              <text class="aside-arrow">›</text>
            </view>
            <view class="featured-desc">{{ item.description }}</view>
            <view class="featured-foot">
              <text class="featured-eta">{{ item.footnote }}</text>
              <view class="featured-ic-circle">
                <image class="feature-icon" :src="item.featureIcon" mode="aspectFit" />
              </view>
            </view>
          </view>
        </view>
        <view v-else-if="block.items && block.items.length" class="stage-block">
          <view class="stage-head">
            <view class="stage-head-left">
              <view class="stage-bar"></view>
              <text class="stage-title">{{ block.title }}</text>
            </view>
            <text v-if="block.subtitle" class="stage-pill">{{ block.subtitle }}</text>
          </view>
          <view class="service-grid">
            <view v-for="item in block.items" :key="item.key" class="svc-item" @click.stop="entry(item)">
              <view class="svc-icon">
                <image class="grid-icon" :src="item.displayIcon" mode="aspectFit" />
              </view>
              <view class="svc-copy">
                <text class="s-strong">{{ item.name }}</text>
                <text class="s-span">{{ item.description }}</text>
              </view>
            </view>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>
<script>
const paths = {
  contact:
    '<path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/>',
  lockpassword: '<rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/>',
  wifi: '<path d="M5 12.55a11 11 0 0 1 14.08 0"/><path d="M8.53 16.11a6 6 0 0 1 6.95 0"/><line x1="12" y1="20" x2="12.01" y2="20"/>',
  renewal:
    '<rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>',
  breakfast:
    '<path d="M18 8h1a4 4 0 0 1 0 8h-1"/><path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z"/><line x1="6" y1="1" x2="6" y2="4"/><line x1="10" y1="1" x2="10" y2="4"/><line x1="14" y1="1" x2="14" y2="4"/>',
  delivery:
    '<path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>',
  cleaning:
    '<path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2z"/>',
  selectroom:
    '<path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/>',
  transfer:
    '<path d="M5 17H4a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2h-1"/><circle cx="7.5" cy="17.5" r="2.5"/><circle cx="16.5" cy="17.5" r="2.5"/>',
  invoice:
    '<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/>',
  feedback: '<path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>',
}

function lineIcon(key, color) {
  const body = paths[key] || paths.selectroom
  const svg =
    '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="' +
    color +
    '" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">' +
    body +
    '</svg>'
  return 'data:image/svg+xml,' + encodeURIComponent(svg)
}

const palettes = {
  cool: { accent: '#3B52B8', page: '#f5f7fb', memberGreeting: false, lightHeader: false,
    copy: ['酒店礼宾 · 行程管家', '已为您就绪全流程入住礼遇与客房服务'] },
  soft: { accent: '#4E3E8C', page: '#f5f6f8', memberGreeting: true, lightHeader: false,
    copy: ['官方直订 · 住中助手', '住前选房、住中管家、离店极速开票一站直达'] },
  warm: { accent: '#243B1F', page: '#f6f6f1', memberGreeting: false, lightHeader: true, header: '#e8ebe2',
    copy: ['旅居生活 · 专属管家', '愿您在此松弛安顿，所需随时为您送达'] },
}

function serviceColors(theme, color) {
  const palette = palettes[theme] || palettes.cool
  const brand = /^#[a-f0-9]{6}$/i.test(color) ? color : palette.accent
  const rgb = brand
    .slice(1)
    .match(/../g)
    .map((v) => parseInt(v, 16))
  const mix = (target, ratio) =>
    '#' +
    rgb
      .map((v, i) =>
        Math.round(v + (target[i] - v) * ratio)
          .toString(16)
          .padStart(2, '0'),
      )
      .join('')
  const lum = (rgb[0] * 0.2126 + rgb[1] * 0.7152 + rgb[2] * 0.0722) / 255
  const ink = lum > 0.62 ? mix([20, 24, 32], 0.42) : brand
  const rgba = (alpha) => 'rgba(' + rgb.join(',') + ',' + alpha + ')'
  const values = {
    brand,
    'brand-light': mix([255, 255, 255], 0.16),
    'brand-deep': mix([10, 14, 24], 0.28),
    'brand-rgb': rgb.join(','),
    'brand-text': ink,
    'brand-on': lum > 0.68 ? '#1F242D' : '#FFFFFF',
    'brand-soft': rgba(0.095),
    'brand-softer': rgba(0.048),
    'brand-border': rgba(0.22),
    'brand-shadow': '0 8px 20px ' + rgba(0.24),
  }
  return {
    ...palette, ink, headerColor: palette.header || brand,
    headerText: palette.lightHeader ? '#000000' : '#ffffff',
    contactIcon: palette.lightHeader ? ink : '#ffffff',
    style: Object.keys(values)
      .map((k) => '--' + k + ':' + values[k] + ';')
      .join(''),
  }
}

export default {
  props: {
    config: { type: Object, required: true },
    color: String,
    guest: String,
    memberLevel: String,
    stay: Object,
    count: Number,
    progress: Object,

    navHeight: Number,
  },
  emits: ['action', 'entry'],
  data() {
    return { stage: 'all' }
  },
  computed: {
    themeClass() {
      return 'design-' + (this.config.theme || 'cool')
    },
    colors() {
      return serviceColors(this.config.theme, this.color)
    },
    themeCopy() {
      return this.colors.copy
    },
    greeting() {
      if (this.colors.memberGreeting && this.memberLevel) return '您好，尊敬的' + this.memberLevel
      const hour = new Date().getHours()
      return (
        (hour < 11 ? '早安' : hour < 14 ? '午安' : hour < 18 ? '下午好' : '晚上好') +
        '，' +
        (this.guest || '欢迎入住')
      )
    },
    heroStyle() {
      const image = this.config.header_bg_image
      const inset = this.navHeight == null ? 88 : Math.max(18, this.navHeight + 12)
      return (
        'padding-top:' +
        inset +
        'px;' +
        (image
          ? 'background-position:center;background-size:cover;background-image:linear-gradient(110deg,rgba(0,0,0,.48),rgba(0,0,0,.24)),url("' +
            encodeURI(image).replace(/"/g, '%22') +
            '");--hero-text:white;--hero-sub:white;color:white;'
          : '')
      )
    },
    contactIcon() {
      return lineIcon('contact', this.colors.contactIcon)
    },
    inHouse() {
      return this.stay && Number(this.stay.status) === 2
    },
    roomNo() {
      return (this.stay.renewal || {}).room_no || this.stay.room_no || '待分房'
    },
    checkout() {
      return (this.stay.renewal || {}).checkout_text || this.stay.endtime
    },
    items() {
      return (this.config.service_items || [])
        .filter((i) => i.enabled)
        .map((i) => ({ ...i, displayIcon: i.icon || lineIcon(i.builtin, this.colors.ink) }))
    },
    quickItems() {
      return this.placed('quick').filter((i) => {
        if (!this.stay) return false
        if (i.builtin === 'renewal')
          return this.stay.renewal?.can_renew || this.stay.renewal?.can_pay_pending
        if (['wifi', 'delivery', 'cleaning'].includes(i.builtin)) return this.stay.assigned_rooms > 0
        return true
      })
    },
    featuredItems() {
      return this.placed('featured')
        .map((item, index) => ({
          ...item,
          featureClass: index ? 'is-gold' : '',
          featureIcon: item.icon || lineIcon(item.builtin, index ? '#9b7432' : this.colors.ink),
        }))
        .filter((i) => this.effectiveStage === 'all' || i.stage === this.effectiveStage)
    },
    blocks() {
      return (this.config.blocks || []).filter((b) => b.enabled)
    },
    effectiveStage() {
      return this.blocks.some((b) => b.key === 'tabs') && this.blocks.some((b) => b.key === this.stage)
        ? this.stage
        : 'all'
    },
    tabs() {
      const tabs = ['tabs', 'pre', 'during', 'post']
        .map((k) => this.blocks.find((b) => b.key === k))
        .filter(Boolean)
      return tabs.map((b) => ({
        key: b.key === 'tabs' ? 'all' : b.key,
        title: b.title,
        activeClass: (b.key === 'tabs' ? 'all' : b.key) === this.effectiveStage ? 'is-active' : '',
      }))
    },
    visibleBlocks() {
      const featured = this.blocks.some((b) => b.key === 'featured') ? this.config.featured || [] : []
      return this.blocks.map((b) => {
        if (!['pre', 'during', 'post'].includes(b.key)) return b
        const items = this.items.filter((i) => i.stage === b.key && !featured.includes(i.key))
        return { ...b, items: this.effectiveStage === 'all' || this.effectiveStage === b.key ? items : [] }
      })
    },
  },
  methods: {
    placed(field) {
      return (this.config[field] || []).map((k) => this.items.find((i) => i.key === k)).filter(Boolean)
    },
    setStage(key) {
      this.stage = key
    },
    action(name) {
      this.$emit('action', name)
    },
    entry(item) {
      this.$emit('entry', item)
    },
  },
}
</script>
<style scoped>
.service-design {
  --brand: #3b52b8;
  --brand-light: #5573e0;
  --brand-deep: #293d94;
  --brand-rgb: 59, 82, 184;
  --brand-text: #2e42a2;
  --brand-on: #ffffff;
  --brand-soft: rgba(59, 82, 184, 0.09);
  --brand-softer: rgba(59, 82, 184, 0.045);
  --brand-border: rgba(59, 82, 184, 0.18);
  --brand-shadow: 0 8px 20px rgba(59, 82, 184, 0.24);
  --page-bg: #f5f7fb;
  --card-bg: #ffffff;
  --subtle-bg: #f1f4fa;
  --tint-bg: #eef3ff;
  --border: #e8edf6;
  --divider: #eef1f7;
  --text: #1a1f36;
  --text-sub: #4e5969;
  --text-muted: #86909c;
  --gold-bg: #fff6e6;
  --gold-text: #9b5b10;
  --gold-border: rgba(155, 91, 16, 0.18);
  --r-card: 18px;
  --r-inner: 13px;
  --r-btn: 999px;
  --r-chip: 999px;
  --shadow-card: 0 6px 22px rgba(28, 45, 98, 0.055);
  --card-border: 1px solid rgba(255, 255, 255, 0.92);
  --hero-bg: linear-gradient(155deg, var(--brand-light) 0%, var(--brand) 54%, var(--brand-deep) 100%);
  --hero-text: #ffffff;
  --hero-sub: rgba(255, 255, 255, 0.84);
  --hero-glass: rgba(255, 255, 255, 0.18);
  --hero-glass-border: rgba(255, 255, 255, 0.3);
  --font-sans:
    -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
}
/* 典雅紫主题基因：典雅深紫韵、干练克制圆角、香槟金微点缀 */
.design-soft {
  --page-bg: #f5f6f8;
  --card-bg: #ffffff;
  --subtle-bg: #f4f3f9;
  --tint-bg: #f2effa;
  --border: #eaeaf0;
  --divider: #f0f1f5;
  --text: #1a1c24;
  --text-sub: #5e6473;
  --text-muted: #8f96a6;
  --gold-bg: #fbf5e8;
  --gold-text: #9b7432;
  --gold-border: rgba(155, 116, 50, 0.22);
  --r-card: 12px;
  --r-inner: 9px;
  --r-btn: 999px;
  --r-chip: 8px;
  --shadow-card: 0 4px 16px rgba(24, 20, 52, 0.048);
  --card-border: 1px solid rgba(24, 20, 52, 0.04);
  --hero-bg: linear-gradient(155deg, var(--brand) 0%, var(--brand-deep) 100%);
}
/* 松烟绿主题基因：宣纸暖米白、彻底抛弃沉重色块、东方留白与细线方正美 */
.design-warm {
  --page-bg: #f6f6f1;
  --card-bg: #ffffff;
  --subtle-bg: #f2f1ea;
  --tint-bg: #ecefe7;
  --border: #e6e5dc;
  --divider: #ecebe3;
  --text: #1f231e;
  --text-sub: #5d635a;
  --text-muted: #8a8f86;
  --gold-bg: #f2ecdd;
  --gold-text: #5e4f2f;
  --gold-border: rgba(114, 98, 61, 0.2);
  --r-card: 10px;
  --r-inner: 8px;
  --r-btn: 7px;
  --r-chip: 6px;
  --shadow-card: 0 2px 10px rgba(31, 35, 30, 0.032);
  --card-border: 1px solid #e6e5dc;
  /* 松烟绿独有浅色宣纸雾韵抬头 */
  --hero-bg: linear-gradient(180deg, #e8ebe2 0%, #f1f2ec 58%, #f6f6f1 100%);
  --hero-text: #1f231e;
  --hero-sub: #646a61;
  --hero-glass: rgba(255, 255, 255, 0.76);
  --hero-glass-border: #dfdfd4;
}

.hero-zone {
  position: relative;
  padding: 88px 18px 66px;
  background: var(--hero-bg);
  color: var(--hero-text);
  overflow: hidden;
  transition:
    background 0.35s ease,
    color 0.25s ease;
}
.design-cool .hero-zone {
  border-radius: 0 0 26px 26px;
}
.design-soft .hero-zone {
  padding-bottom: 58px;
}
.design-warm .hero-zone {
  padding: 88px 18px 26px;
}
.hero-orb {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
}
.hero-orb-1 {
  width: 210px;
  height: 210px;
  right: -60px;
  top: -60px;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.22) 0%, transparent 70%);
}
.hero-orb-2 {
  width: 160px;
  height: 160px;
  left: -40px;
  bottom: -30px;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.12) 0%, transparent 72%);
}
.design-warm .hero-orb-1 {
  background: radial-gradient(circle, rgba(var(--brand-rgb), 0.1) 0%, transparent 70%);
}
.hero-top-row {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 12px;
}
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 11px;
  border-radius: var(--r-chip);
  background: var(--hero-glass);
  border: 1px solid var(--hero-glass-border);
  font-size: 11px;
  font-weight: 500;
  margin-bottom: 10px;
  letter-spacing: 0.4px;
}
.hero-badge-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #f4dca8;
}
.design-warm .hero-badge-dot {
  background: var(--brand);
}
.hero-title {
  font-size: 24px;
  font-weight: 700;
  line-height: 1.24;
  letter-spacing: 0.3px;
}
.design-warm .hero-title {
  font-weight: 600;
  letter-spacing: 0.8px;
}
.hero-sub {
  margin-top: 6px;
  font-size: 12.5px;
  color: var(--hero-sub);
  line-height: 1.45;
}
.concierge-pill {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 7px 12px 7px 8px;
  border-radius: var(--r-btn);
  background: var(--hero-glass);
  border: 1px solid var(--hero-glass-border);
  color: var(--hero-text);
  cursor: pointer;
  transition:
    transform 0.16s ease,
    opacity 0.16s ease;
}
.concierge-pill:active {
  transform: scale(0.96);
}
.concierge-ic {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.22);
  display: flex;
  align-items: center;
  justify-content: center;
}
.design-warm .concierge-ic {
  background: var(--brand-soft);
  color: var(--brand);
}
.concierge-copy {
  display: flex;
  flex-direction: column;
  text-align: left;
}
.concierge-copy .s-strong {
  font-size: 12px;
  font-weight: 600;
  line-height: 1.2;
}
.concierge-copy .s-span {
  font-size: 10px;
  opacity: 0.78;
  margin-top: 2px;
}
/* 主体内容区 */
.main-body {
  position: relative;
  z-index: 5;
  padding: 0 14px;
  margin-top: -42px;
}
.design-warm .main-body {
  margin-top: 0;
}
/* 超级在住行程控台卡（核心视觉焦点） */
.stay-hero-card {
  background: var(--card-bg);
  border-radius: var(--r-card);
  border: var(--card-border);
  box-shadow: var(--shadow-card);
  padding: 16px;
  margin-bottom: 14px;
  position: relative;
  overflow: hidden;
}
.design-soft .stay-hero-card {
  box-shadow: 0 8px 24px rgba(24, 20, 52, 0.08);
}
.stay-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}
.stay-hotel {
  display: flex;
  align-items: center;
  gap: 7px;
  min-width: 0;
}
.stay-live-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #16a34a;
  box-shadow: 0 0 0 3px rgba(22, 163, 74, 0.16);
  flex-shrink: 0;
}
.stay-hotel-name {
  font-size: 12.5px;
  font-weight: 600;
  color: var(--text-sub);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.stay-switch-pill {
  font-size: 11px;
  font-weight: 600;
  color: var(--brand-text);
  background: var(--brand-soft);
  padding: 3px 9px;
  border-radius: var(--r-chip);
  cursor: pointer;
  flex-shrink: 0;
}
.stay-room-hero {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-top: 12px;
  gap: 12px;
}
.stay-room-left {
  min-width: 0;
}
.stay-room-type {
  font-size: 17px;
  font-weight: 700;
  color: var(--text);
  line-height: 1.3;
}
.design-warm .stay-room-type {
  font-weight: 600;
  letter-spacing: 0.4px;
}
.stay-date-meta {
  margin-top: 5px;
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: var(--text-muted);
  font-variant-numeric: tabular-nums;
}
.stay-date-tag {
  padding: 2px 7px;
  border-radius: 5px;
  background: var(--gold-bg);
  color: var(--gold-text);
  font-size: 10.5px;
  font-weight: 600;
}
.room-number-plate {
  flex-shrink: 0;
  padding: 6px 12px;
  border-radius: var(--r-inner);
  background: var(--tint-bg);
  border: 1px solid var(--brand-border);
  text-align: center;
}
.design-warm .room-number-plate {
  background: var(--gold-bg);
  border-color: var(--gold-border);
}
.room-number-plate .s-span {
  display: block;
  font-size: 10px;
  color: var(--text-muted);
}
.room-number-plate .s-strong {
  display: block;
  font-size: 18px;
  font-weight: 700;
  color: var(--brand-text);
  line-height: 1.15;
  font-variant-numeric: tabular-nums;
}
.design-warm .room-number-plate .s-strong {
  color: var(--gold-text);
}
/* 卡内四大高频快捷操作行 */
.stay-quick-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 8px;
  margin-top: 14px;
  padding-top: 14px;
  border-top: 1px solid var(--divider);
}
.stay-quick-item {
  min-width: 0;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 9px 4px;
  border-radius: var(--r-inner);
  background: var(--subtle-bg);
  cursor: pointer;
  transition:
    transform 0.16s ease,
    background 0.18s ease;
}
.stay-quick-item:hover {
  background: var(--tint-bg);
}
.stay-quick-item:active {
  transform: scale(0.95);
}
.stay-quick-ic {
  width: 32px;
  height: 32px;
  border-radius: 10px;
  background: var(--card-bg);
  color: var(--brand-text);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.05);
}
.design-warm .stay-quick-ic {
  border: 1px solid var(--border);
  box-shadow: none;
  border-radius: 7px;
}
.stay-quick-item .s-span {
  font-size: 11px;
  font-weight: 600;
  color: var(--text-sub);
}
/* 未入住状态引导卡 */
.prestay-card {
  background: var(--card-bg);
  border-radius: var(--r-card);
  border: var(--card-border);
  box-shadow: var(--shadow-card);
  padding: 18px 16px;
  margin-bottom: 14px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
.prestay-copy .s-strong {
  display: block;
  font-size: 15px;
  font-weight: 700;
  color: var(--text);
}
.prestay-copy .s-span {
  display: block;
  margin-top: 4px;
  font-size: 12px;
  color: var(--text-muted);
}
.prestay-cta {
  flex-shrink: 0;
  padding: 9px 16px;
  border-radius: var(--r-btn);
  background: var(--brand);
  color: var(--brand-on);
  font-size: 12.5px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: var(--brand-shadow);
}
/* 实时服务动态进度条（提交服务后即时反馈） */
.live-progress-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 11px 14px;
  margin-bottom: 14px;
  border-radius: var(--r-card);
  background: var(--gold-bg);
  border: 1px solid var(--gold-border);
  cursor: pointer;
}
.live-progress-left {
  display: flex;
  align-items: center;
  gap: 9px;
  min-width: 0;
}
.live-pulse {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--gold-text);
  animation: pulse 1.6s infinite;
  flex-shrink: 0;
}
@keyframes pulse {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.45;
    transform: scale(1.3);
  }
}
.live-progress-text {
  font-size: 12px;
  font-weight: 600;
  color: var(--gold-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.live-progress-more {
  font-size: 11px;
  font-weight: 600;
  color: var(--gold-text);
  flex-shrink: 0;
}
/* 三阶段悬浮切换栏 */
.stage-tabs {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 5px;
  margin-bottom: 14px;
  background: var(--card-bg);
  border-radius: var(--r-card);
  border: var(--card-border);
  box-shadow: var(--shadow-card);
}
.design-cool .stage-tabs {
  border-radius: 999px;
}
.design-soft .stage-tabs {
  padding: 0 6px;
  gap: 0;
}
.stage-tab {
  flex: 1;
  height: 38px;
  border-radius: var(--r-inner);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-sub);
  cursor: pointer;
  transition: all 0.2s ease;
}
.design-cool .stage-tab {
  border-radius: 999px;
}
.stage-tab.is-active {
  font-weight: 700;
  color: var(--brand-text);
  background: var(--brand-soft);
}
.design-cool .stage-tab.is-active {
  background: linear-gradient(135deg, var(--brand-light) 0%, var(--brand) 100%);
  color: var(--brand-on);
  box-shadow: 0 4px 12px rgba(var(--brand-rgb), 0.26);
}
.design-soft .stage-tab.is-active {
  background: transparent;
}
.design-soft .stage-tab.is-active::after {
  content: '';
  position: absolute;
  bottom: 4px;
  width: 22px;
  height: 3px;
  border-radius: 99px;
  background: var(--brand);
}
.design-warm .stage-tab.is-active {
  background: var(--subtle-bg);
  font-weight: 600;
}
.design-warm .stage-tab.is-active::after {
  content: '';
  position: absolute;
  bottom: 4px;
  width: 14px;
  height: 2px;
  background: var(--brand);
}
/* 精选高频双大卡（住中明星服务） */
.featured-pair {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px;
  margin-bottom: 12px;
}
.featured-card {
  position: relative;
  overflow: hidden;
  min-width: 0;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  padding: 11px 12px;
  border-radius: var(--r-card);
  background: var(--card-bg);
  border: var(--card-border);
  box-shadow: var(--shadow-card);
  cursor: pointer;
  transition:
    transform 0.16s ease,
    border-color 0.18s ease;
}
.featured-card:hover {
  border-color: var(--brand-border);
}
.featured-card:active {
  transform: scale(0.97);
}
.featured-tag {
  align-self: flex-start;
  display: inline-block;
  padding: 2px 7px;
  border-radius: var(--r-chip);
  font-size: 10px;
  font-weight: 600;
  background: var(--brand-soft);
  color: var(--brand-text);
  margin-bottom: 6px;
}
.featured-card.is-gold .featured-tag {
  background: var(--gold-bg);
  color: var(--gold-text);
}
.featured-title {
  font-size: 14px;
  font-weight: 700;
  color: var(--text);
  line-height: 1.3;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
}
.featured-desc {
  margin-top: 3px;
  font-size: 11px;
  color: var(--text-muted);
  line-height: 1.38;
}
.featured-foot {
  margin-top: auto;
  padding-top: 8px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
}
.featured-eta {
  min-width: 0;
  font-size: 10.5px;
  font-weight: 600;
  color: var(--brand-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.featured-ic-circle {
  width: 28px;
  height: 28px;
  border-radius: 9px;
  background: var(--tint-bg);
  color: var(--brand-text);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.design-warm .featured-ic-circle {
  background: var(--subtle-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
}
/* 分阶段服务大卡片 */
.stage-block {
  box-sizing: border-box;
  background: var(--card-bg);
  border-radius: var(--r-card);
  border: var(--card-border);
  box-shadow: var(--shadow-card);
  padding: 16px 14px 14px;
  margin-bottom: 14px;
}
.stage-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 14px;
}
.stage-head-left {
  display: flex;
  align-items: center;
  gap: 8px;
}
.stage-bar {
  width: 3.5px;
  height: 15px;
  border-radius: 99px;
  background: var(--brand);
}
.design-warm .stage-bar {
  width: 2px;
  border-radius: 1px;
}
.stage-title {
  font-size: 15.5px;
  font-weight: 700;
  color: var(--text);
}
.design-warm .stage-title {
  font-weight: 600;
  letter-spacing: 0.6px;
}
.stage-pill {
  padding: 3px 9px;
  border-radius: var(--r-chip);
  font-size: 10.5px;
  font-weight: 500;
  background: var(--subtle-bg);
  color: var(--text-muted);
}
.design-soft .stage-pill,
.design-warm .stage-pill {
  background: var(--gold-bg);
  color: var(--gold-text);
}
.service-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px;
  width: 100%;
  box-sizing: border-box;
}
.svc-item {
  min-width: 0;
  box-sizing: border-box;
  overflow: hidden;
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 11px 10px;
  border-radius: var(--r-inner);
  background: var(--subtle-bg);
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 0.16s ease;
}
.design-warm .svc-item {
  background: #ffffff;
  border-color: var(--border);
}
.svc-item:hover {
  border-color: var(--brand-border);
  background: var(--tint-bg);
}
.svc-item:active {
  transform: scale(0.97);
}
.svc-icon {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  background: var(--card-bg);
  color: var(--brand-text);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: 0 2px 8px rgba(15, 23, 42, 0.045);
}
.design-cool .svc-icon {
  background: var(--tint-bg);
  box-shadow: none;
}
.design-warm .svc-icon {
  background: var(--subtle-bg);
  border: 1px solid var(--border);
  box-shadow: none;
  border-radius: 8px;
}
.svc-copy {
  flex: 1;
  min-width: 0;
  overflow: hidden;
}
.svc-copy .s-strong {
  display: block;
  font-size: 13.5px;
  font-weight: 600;
  color: var(--text);
  line-height: 1.25;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.svc-copy .s-span {
  display: block;
  margin-top: 3px;
  font-size: 11px;
  color: var(--text-muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.service-design {
  background: var(--page-bg);
  color: var(--text);
  font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', sans-serif;
  line-height: normal;
  padding-bottom: 12px;
}
.hero-copy {
  flex: 1;
  min-width: 0;
}
.quick-icon {
  width: 16px;
  height: 16px;
}
.feature-icon {
  width: 15px;
  height: 15px;
}
.grid-icon {
  width: 18px;
  height: 18px;
}
.phone-icon {
  width: 14px;
  height: 14px;
}
.aside-arrow {
  font-weight: 400;
  color: var(--text-muted);
}
.featured-card.is-gold .featured-eta {
  color: var(--gold-text);
}
.featured-card.is-gold .featured-ic-circle {
  background: var(--gold-bg);
}
.room-number-plate {
  max-width: 42%;
}
.room-number-plate .s-strong {
  overflow-wrap: anywhere;
}
.svc-copy {
  min-width: 0;
}
.design-soft .hero-title {font-size:20px;text-wrap:balance}
@media (max-width: 360px) {
  .hero-zone {padding-left:12px;padding-right:12px}
  .hero-title {font-size:19px}
  .hero-sub {font-size:11px}
  .main-body {padding:0 9px}
  .stage-tab {font-size:12px;padding-left:0;padding-right:0}
  .stay-hero-card {padding:12px}
  .stay-date-tag {white-space:nowrap;flex-shrink:0}
  .svc-item {padding:10px 7px}
  .stay-quick-item .s-span {font-size:11px}
}
</style>
