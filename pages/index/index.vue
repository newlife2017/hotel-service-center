<template>
  <view class="demo" :style="{ '--accent': theme.color }">
    <view class="toolbar">
      <view class="choices">
        <button v-for="item in themes" :key="item.key" :class="{active:item.key===theme.key}" @click="theme=item">
          <text class="swatch" :style="{background:item.color}"></text>{{item.name}}
        </button>
      </view>
      <view class="line">
        <text>模拟行程</text>
        <button v-for="(item,i) in trips" :key="item.id" :class="{selected:current===i}" @click="switchTrip(i)">{{item.label}}</button>
        <button @click="reset">重置</button>
      </view>
    </view>
    <shoubian-service :key="cycle" :config="config" :nav-height="10" :stay="trip.status?trip:null"
      :count="trip.status?2:0" guest="林先生" member-level="金卡会员" :progress="latest"
      @action="open" @entry="handleEntry" />
    <view v-if="panel" class="mask" @click="panel=''">
      <view class="sheet" @click.stop="noop">
        <view class="sheet-head">
          <text>{{title}}</text>
          <button class="close" @click="panel=''">关闭</button>
        </view>
        <view v-if="panel==='orders' || panel==='prestay' || panel==='choose'">
          <view class="desc">{{panel==='choose'?'请选择已入住的行程。':'选择一笔模拟行程。'}}</view>
          <button v-for="(t,i) in trips.slice(0,2)" :key="t.id" class="card" :disabled="panel==='choose' && i!==0" @click="switchTrip(i)">
            {{t.label}} · {{t.roomname}}　{{t.room_no || '未分房'}}
          </button>
        </view>
        <view v-else-if="panel==='progress'">
          <view class="desc">{{trip.store_name}} · {{trip.room_no}} 房</view>
          <view v-for="(task,i) in history" :key="i" class="record">{{task.name}} · {{task.content}} · {{task.status}}</view>
          <button v-if="latest && latest.status!=='已完成'" class="primary" @click="advance">模拟{{latest.status==='待处理'?'接单':'完成'}}</button>
        </view>
        <view v-else-if="panel==='delivery'||panel==='cleaning'">
          <view class="desc">{{trip.store_name}} · {{trip.room_no}} 房</view>
          <view class="options">
            <button v-for="s in options" :key="s" :class="{chosen:choice===s}" @click="choice=s">{{s}}</button>
          </view>
          <view v-if="panel==='delivery'" class="count">
            <text>数量</text><button :disabled="amount<=1" @click="amount--">−</button>
            <text>{{amount}}</text><button :disabled="amount>=5" @click="amount++">＋</button>
          </view>
          <view v-else class="options">
            <button v-for="s in slots" :key="s" :class="{chosen:slot===s}" @click="slot=s">{{s}}</button>
          </view>
          <button class="primary" @click="submit">模拟提交</button>
        </view>
        <view v-else>
          <view class="desc">{{message}}</view>
          <button v-if="panel==='before'" class="primary" @click="switchTrip(1)">查看待入住行程</button>
          <button v-else-if="panel==='after'" class="primary" @click="switchTrip(0)">查看在住行程</button>
        </view>
        <view class="hint">仅供体验，不会联系酒店或提交真实请求。</view>
      </view>
    </view>
  </view>
</template>
<script setup>
import {ref,computed} from 'vue'
const themes=[
  {key:'cool',name:'冷灰圆角',color:'#3B52B8'},
  {key:'soft',name:'雅灰紧凑',color:'#4E3E8C'},
  {key:'warm',name:'暖白细框',color:'#243B1F'}
]
const theme=ref(themes[0])
const blocks=[
  ['stay','开启舒心旅居行程','预订后可查看行程，办理入住后可申请客房服务'],
  ['progress','服务进度','查看'],['tabs','全部服务'],['featured','推荐服务'],
  ['pre','住前筹备','行前准备'],['during','住中畅享','入住专享'],['post','离店关怀','离店无忧']
].map(([key,title,subtitle])=>({key,title,subtitle,enabled:true}))
const services=[
  ['selectroom','自助选房','pre','挑选楼层和房间'],
  ['transfer','预约接机','pre','登记抵达时间'],
  ['wifi','客房 Wi-Fi','during','查看客房网络','连 Wi-Fi'],
  ['breakfast','早餐信息','during','位置与供餐时间','早餐礼遇'],
  ['lockpassword','开锁密码','during','查看本房间密码','门锁密码'],
  ['renewal','在线续住','during','查看续住日期','续住'],
  ['delivery','客房送物','during','矿泉水、枕头、洗漱用品送至房间','','客房用品','自选物品和数量'],
  ['cleaning','预约打扫','during','自选打扫时段，更换床品或补充用品','','自选时段','按需安排'],
  ['invoice','电子发票','post','抬头与接收邮箱'],
  ['feedback','意见反馈','post','向门店反馈']
].map(([key,name,stage,description,quick_label,tag,footnote])=>({key,builtin:key,name,stage,description,quick_label,tag,footnote,enabled:true}))
const config=computed(()=>({
  theme:theme.value.key,blocks,service_items:services,contact_title:'服务管家',contact_subtitle:'联系前台',
  quick:['lockpassword','wifi','renewal','breakfast'],featured:['delivery','cleaning']
}))
function day(n) {
  const d=new Date()
  d.setDate(d.getDate()+n)
  return String(d.getMonth()+1).padStart(2,'0')+'.'+String(d.getDate()).padStart(2,'0')+' 12:00'
}
const trips=[
  {id:1,label:'在住',status:2,store_name:'湖畔酒店 · 春晓店',roomname:'湖景大床房',room_no:'1208',assigned_rooms:1,endtime:day(1),renewal:{can_renew:true}},
  {id:2,label:'待入住',status:1,store_name:'湖畔酒店 · 花园店',roomname:'庭院双床房',assigned_rooms:0,endtime:day(4)},
  {id:3,label:'无订单',status:0}
]
const current=ref(0),trip=computed(()=>trips[current.value]),cycle=ref(0)
const initial=()=>[{name:'客房送物',content:'矿泉水 × 2',status:'处理中'}]
const history=ref(initial())
const latest=computed(()=>trip.value.status===2?history.value[0]:null)
const panel=ref(''),choice=ref(''),amount=ref(1),slots=['立即','明早 8–10 点','明午 2–4 点'],slot=ref(slots[0])
const options=computed(()=>panel.value==='delivery'?['矿泉水','毛巾','枕头','洗漱用品']:['全面清扫','更换床品','清理垃圾'])
const info={
  contact:'前台分机 0。这里仅展示联系入口，不拨打电话。',
  wifi:'1208 房 · 演示网络 Lake-Guest。此示例不读取或连接设备网络。',
  breakfast:'一楼湖景餐厅 · 07:00–10:00。示例订单含双早。',
  lockpassword:'1208 房 · 密码演示位 ••••••。实际信息需由酒店核对权限后获取。',
  renewal:'当前预计 '+day(1)+' 离店。续住一晚后预计 '+day(2)+' 离店，需重新确认房价和房量。',
  selectroom:'庭院双床房 · 示例可选 603、605。具体可选房号由酒店确认。',
  transfer:'示例行程可登记航班和抵达时间，实际接机需由酒店确认。',
  invoice:'开票时请准备抬头和接收邮箱。本页不收集开票资料。',
  feedback:'可向门店反馈入住体验。本页不收集或发送意见。',
  before:'请先选择一笔待入住行程。',after:'这项服务需关联订单。'
}
const title=computed(()=>({contact:'联系前台',progress:'服务进度',orders:'切换订单',prestay:'模拟行程',choose:'需要在住订单',before:'住前服务',after:'查看行程'})[panel.value]||services.find(s=>s.key===panel.value)?.name)
const message=computed(()=>info[panel.value])
function noop(){}
function open(key){ panel.value=key }
function switchTrip(i){ current.value=i; panel.value=''; cycle.value++ }
function reset(){ theme.value=themes[0];history.value=initial();switchTrip(0) }
function handleEntry(item){
  if(item.stage==='during' && trip.value.status!==2) return open('choose')
  if(item.stage==='pre' && trip.value.status!==1) return open('before')
  if(item.key==='invoice' && !trip.value.status) return open('after')
  open(item.key)
  choice.value=options.value[0];amount.value=1;slot.value=slots[0]
}
function submit(){
  if(trip.value.status!==2||!['delivery','cleaning'].includes(panel.value))return
  const content=choice.value+(panel.value==='delivery'?' × '+amount.value:' · '+slot.value)
  history.value.unshift({name:title.value,content,status:'待处理'})
  open('progress')
}
function advance(){ latest.value.status=latest.value.status==='待处理'?'处理中':'已完成' }
</script>
<style scoped>
.demo{max-width:480px;margin:0 auto;color:#20293d;font:14px/1.5 -apple-system,BlinkMacSystemFont,"PingFang SC",sans-serif;background:#fff}
.toolbar{padding:10px 10px 7px;background:#fff}
.choices,.line,.count,.options,.sheet-head{display:flex;align-items:center;gap:6px}
.choices{border-radius:12px;background:#f2f4f8;padding:4px}
.demo button{font:inherit;font-size:13px;line-height:34px;cursor:pointer;margin:0;padding:0 6px;background:transparent;color:#506077;border:0;border-radius:9px;white-space:nowrap}
.demo button:after{border:0}
.choices button{flex:1;display:flex;align-items:center;justify-content:center;gap:5px}
.choices .active{background:white;color:var(--accent);box-shadow:0 2px 5px #2032451c;font-weight:700}
.swatch{width:9px;height:9px;border-radius:50%}
.line{justify-content:space-between;margin-top:7px;font-size:12px;color:#64748b;padding-left:5px}
.line .selected,.options .chosen{background:var(--accent);color:white}
.mask{position:fixed;inset:0;z-index:999;display:flex;align-items:flex-end;justify-content:center;background:rgba(14,22,42,.42)}
.sheet{background:#fff;border-radius:22px 22px 0 0;width:100%;max-width:480px;max-height:85vh;overflow:auto;box-sizing:border-box;padding:20px 18px calc(20px + env(safe-area-inset-bottom))}
.sheet-head{font-size:19px;font-weight:700;justify-content:space-between}
.desc,.record,.options,.count,.card{margin-top:14px!important}
.desc{line-height:1.8;color:#384557}
.record,.sheet .card,.options button,.count button{background:#f2f4f8;border-radius:10px;padding:6px 12px}
.record{padding:14px}.sheet .card{width:100%}.options{flex-wrap:wrap}.options .chosen{color:white;background:var(--accent)}
.count{gap:18px}.count button{width:42px}.sheet button[disabled]{opacity:.45}
.sheet .primary{margin-top:20px;background:var(--accent);width:100%;line-height:44px;color:white;font-size:15px}
.hint{font-size:12px;color:#697387;margin-top:16px}
@media(max-width:350px){.choices button,.line button{font-size:12px;padding:0 3px}.line{gap:2px}}
</style>
