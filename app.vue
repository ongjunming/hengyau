<script setup lang="ts">
import {
  ArrowDown,
  ArrowLeft,
  ArrowUpRight,
  BookOpen,
  Brush,
  ChevronLeft,
  ChevronRight,
  Clock3,
  Flame,
  Hand,
  HeartHandshake,
  Mail,
  MapPin,
  Maximize2,
  Menu,
  Ruler,
  Sparkles,
  Wind,
  X,
} from '@lucide/vue'

type Locale = 'zh' | 'en'
type View = 'home' | 'catalog'

const locale = ref<Locale>('zh')
const currentView = ref<View>('home')
const menuOpen = ref(false)
const scrolled = ref(false)
const scrollProgress = ref(0)
const viewportWidth = ref<number | null>(null)
const selectedProductIndex = ref<number | null>(null)
const selectedPhotoIndex = ref<number | null>(null)
const standalonePhoto = ref<{ image: string, alt: string, meta: string } | null>(null)
const pendingHomeSection = ref<string | null>(null)
const catalogDialog = ref<HTMLDialogElement | null>(null)
const photoDialog = ref<HTMLDialogElement | null>(null)
const albumTrack = ref<HTMLElement | null>(null)
const albumActiveIndex = ref(0)
const heroPointer = ref({ x: 64, y: 42 })
const runtimeConfig = useRuntimeConfig()
let revealObserver: IntersectionObserver | null = null
let albumScrollFrame: number | null = null
const albumImagePreloads = new Map<string, HTMLImageElement>()

const onHeroPointerMove = (event: PointerEvent) => {
  const target = event.currentTarget as HTMLElement | null
  if (!target) return
  const rect = target.getBoundingClientRect()
  if (!rect.width || !rect.height) return
  heroPointer.value = {
    x: Math.round(((event.clientX - rect.left) / rect.width) * 100),
    y: Math.round(((event.clientY - rect.top) / rect.height) * 100),
  }
}

const facebookUrl = 'https://www.facebook.com/profile.php?id=100043191953658'
const emailUrl = 'mailto:sainem38@gmail.com'
const mapUrl = 'https://www.bing.com/maps/default.aspx?v=2&pc=FACEBK&mid=8100&where1=LOT%20455%20A%20STOR%20%28SKLC%20A21%2F5%29%20KAMPUNG%20CHUAH%20CHUAH%2071960%20PORT%20DICKSON%20NEGERI%20SEMBILAN.%2C%20Port%20Dickson%2C%20Malaysia&FORM=FBKPL1'
const siteUrl = String(runtimeConfig.public.siteUrl).replace(/\/+$/, '')
const robotsDirective = runtimeConfig.public.preventIndexing
  ? 'noindex, nofollow, noarchive'
  : 'index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1'
const facebookPhotos = [
  { image: '/images/fb-temple-trio-day-v30.webp', thumb: '/images/thumbs/fb-temple-trio-day-v30.webp', category: 'temple', zhTitle: '蓝天庙前三柱手工彩绘龙香', enTitle: 'Three handmade dragon joss sticks at a Malaysian temple', zhMeta: 'PORT DICKSON · 庙前安香', enMeta: 'PORT DICKSON · TEMPLE' },
  { image: '/images/hero-led-night-v30.webp', thumb: '/images/thumbs/hero-led-night-v30.webp', category: 'night', zhTitle: '夜间 LED 亮灯＋龙头喷水大龙香', enTitle: 'LED-lit water-spray giant dragon joss sticks at night', zhMeta: '庙庆现场 · 亮灯喷水', enMeta: 'NIGHT FESTIVAL · LED' },
  { image: '/images/fb-night-led-row-v30.webp', thumb: '/images/thumbs/fb-night-led-row-v30.webp', category: 'night', zhTitle: '夜间庙庆成排亮灯大龙香', enTitle: 'Rows of illuminated dragon joss sticks at night', zhMeta: '庙庆实景 · 夜间灯饰', enMeta: 'NIGHT CEREMONY · ROW' },
  { image: '/images/fb-festival-field-v30.webp', thumb: '/images/thumbs/fb-festival-field-v30.webp', category: 'temple', zhTitle: '数十柱红身大龙香与红灯笼列阵', enTitle: 'Dozens of red dragon joss sticks under festive lanterns', zhMeta: '森美兰 · 大型庆典', enMeta: 'NEGERI SEMBILAN · FESTIVAL' },
  { image: '/images/fb-workshop-craft-row-v30.webp', thumb: '/images/thumbs/fb-workshop-craft-row-v30.webp', category: 'craft', zhTitle: '朱湖工坊一排手工彩绘红身龙香', enTitle: 'Handmade red dragon joss sticks in Kampung Chuah workshop', zhMeta: '朱湖工坊 · 手工制作', enMeta: 'KAMPUNG CHUAH · WORKSHOP' },
  { image: '/images/fb-water-spray-v31.webp', thumb: '/images/thumbs/fb-water-spray-v31.webp', category: 'night', zhTitle: '风调雨顺 · 夜间青龙喷水亮灯香', enTitle: 'Illuminated water-spraying green dragon joss sticks', zhMeta: '夜间主香 · 龙头喷水', enMeta: 'WATER-SPRAY · LED' },
  { image: '/images/fb-temple-army-v31.webp', thumb: '/images/thumbs/fb-temple-army-v31.webp', category: 'temple', zhTitle: '半山庙宇前几十柱龙香壮观列阵', enTitle: 'Full courtyard array of dragon joss sticks at a hillside temple', zhMeta: '全马庙庆 · 成排上架', enMeta: 'MALAYSIA TEMPLE · ARRAY' },
  { image: '/images/fb-dragon-heads-v31.webp', thumb: '/images/thumbs/fb-dragon-heads-v31.webp', category: 'temple', zhTitle: '夕阳庙檐下手工彩绘龙头细节', enTitle: 'Close-up of hand-painted dragon heads at golden hour', zhMeta: '细节实拍 · 手工彩绘', enMeta: 'CRAFT DETAIL · PAINTED' },
  { image: '/images/fb-night-visitor-v31.webp', thumb: '/images/thumbs/fb-night-visitor-v31.webp', category: 'night', zhTitle: '善信仰头拍照见证高身龙香震撼比例', enTitle: 'True towering height of LED dragon joss sticks with visitor scale', zhMeta: '高身比例 · 现场实拍', enMeta: 'TRUE SCALE · NIGHT' },
  { image: '/images/fb-da-er-bo-ye-v31.webp', thumb: '/images/thumbs/fb-da-er-bo-ye-v31.webp', category: 'craft', zhTitle: '立体彩塑大二伯爷香成品实拍', enTitle: 'Hand-sculpted 3D Da Er Bo Ye ceremonial incense', zhMeta: '神诞订制 · 大二伯爷香', enMeta: 'DA ER BO YE · SCULPTED' },
  { image: '/images/fb-palm-scale-v31.webp', thumb: '/images/thumbs/fb-palm-scale-v31.webp', category: 'craft', zhTitle: '高低尺数真人对比 · 按场地配比', enTitle: 'Height comparison of dragon joss sticks with person for scale', zhMeta: '尺数参考 · 真人比例', enMeta: 'SIZE SCALE · REFERENCE' },
  { image: '/images/fb-craftsman-dusk-v31.webp', thumb: '/images/thumbs/fb-craftsman-dusk-v31.webp', category: 'craft', zhTitle: '傍晚师傅爬梯细心检查高身龙香灯饰', enTitle: 'Artisan checking LED wiring on giant dragon joss sticks at dusk', zhMeta: '幕后用心 · 稳妥上架', enMeta: 'BEHIND THE SCENES · INSTALL' },
] as const

type PhotoFilter = 'all' | 'night' | 'temple' | 'craft'
type ProductFilter = 'all' | 'standard' | 'giant' | 'special'

const photoFilter = ref<PhotoFilter>('all')
const productFilter = ref<ProductFilter>('all')

const getThumbPath = (image: string) => image.replace('/images/', '/images/thumbs/')

const filteredPhotos = computed(() => facebookPhotos
  .map((photo, originalIndex) => ({ ...photo, originalIndex }))
  .filter(photo => photoFilter.value === 'all' || photo.category === photoFilter.value))

const upcomingFestivals = [
  { date: '2027-02-06', zh: '2027 农历新年（丁未年）', en: '2027 Chinese New Year', subZh: '新春头炷香与庙庆龙香开放排期', subEn: 'CNY temple dragon joss stick booking open' },
  { date: '2027-02-14', zh: '2027 正月初九天公诞（拜天公）', en: '2027 Jade Emperor Birthday (Tian Gong)', subZh: '8尺–24尺拜天公大龙香提早预订', subEn: 'Book 8–24 ft Tian Gong dragon joss sticks early' },
  { date: '2027-07-27', zh: '2027 关帝圣君千秋宝诞', en: '2027 Guan Di Deity Birthday', subZh: '庙庆神诞手工大龙香与路香订制', subEn: 'Custom temple dragon & roadside incense' },
  { date: '2027-08-16', zh: '2027 中元普度与大二伯爷诞', en: '2027 Hungry Ghost & Da Er Bo Ye Festival', subZh: '大二伯爷香、桃香与大龙香排期', subEn: 'Da Er Bo Ye, peach & giant dragon incense' },
  { date: '2027-10-01', zh: '2027 九皇爷诞庆典', en: '2027 Nine Emperor Gods Festival', subZh: '16尺–24尺高身亮灯大龙香提前留期', subEn: 'Reserve 16–24 ft LED dragon joss sticks early' },
] as const

const nextFestival = computed(() => {
  const now = new Date()
  const todayMidnight = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime()
  const found = upcomingFestivals.find(item => new Date(`${item.date}T00:00:00+08:00`).getTime() >= todayMidnight) ?? upcomingFestivals[0]
  const target = new Date(`${found.date}T00:00:00+08:00`).getTime()
  const days = Math.max(0, Math.ceil((target - todayMidnight) / 86400000))
  return { ...found, days }
})

const copy = {
  zh: {
    nav: { aria: '主要导航', dragon: '龙香', products: '香品目录', craft: '手艺', story: '品牌', contact: '联络' },
    header: { homeLabel: '回到兴耀企业首页', menuLabel: '开启或关闭菜单', facebookLabel: '前往兴耀企业 Facebook 专页', descriptor: 'HENG YAU ENTERPRISE' },
    hero: {
      kicker: '森美兰波德申朱湖 · 三十余年制香老工坊',
      title: '马来西亚手工龙香',
      accent: '庙庆神诞订制。',
      text: '一柱好香，敬神也见心意。兴耀企业三十余年扎根朱湖工坊，手工塑龙、彩绘阴干，专为全马庙庆、天公诞、九皇爷诞与神明宝诞订制 8 尺至 24 尺大龙香。',
      primary: '看龙香实拍',
      secondary: 'WhatsApp 问规格',
      note: '8–24 尺龙香 · LED 亮灯 · 全马庙庆订制',
      imageAlt: '马来西亚兴耀企业庙庆手工彩绘亮灯高身龙香实景',
      productLabel: '龙香',
      productEn: 'DRAGON INCENSE',
      scroll: '向下浏览',
    },
    ribbon: ['龙香', '寺庙用香', '手工塑龙', '兴耀企业', '香火传承'],
    proof: [
      { value: '30+', label: '三十余年制香经验' },
      { value: '8–24 尺', label: '多种龙香尺寸可订制' },
      { value: '朱湖区', label: 'Kampung Chuah 本地工坊' },
    ],
    dragon: {
      label: '我们的主香',
      title: '先是一支香，\n再塑一条龙。',
      body: '粗红香身由香粉压制，顶端可以燃点并留下香灰；彩龙、火焰与祥云只沿香身局部手工固定。看得见香材与香芯，也看得见兴耀的造型手艺。',
      tags: ['庙庆神诞', '多款高度', '手工造型'],
      craftAlt: '工坊中横放制作的长型龙香',
      ceremonyAlt: '庙宇前排列的多柱高身龙香',
      stamp: '主力\n龙香',
    },
    products: {
      label: '香品目录',
      title: '从一柱龙香，\n读懂每一份心意。',
      intro: '所有香品均可按场地、尺数、颜色、造型与灯饰订制。点击产品查看用途与确认资料。',
      explore: '查看完整介绍',
      enquire: 'WhatsApp 查询',
      dialogClose: '关闭介绍',
      historyLabel: '规格说明',
      usesLabel: '适用场合',
      chooseLabel: '订制须知',
      galleryLabel: '放大产品图',
      contactLabel: '不确定应该选几尺？',
      contactText: '把庙宇现场、净高、日期与数量发给我们，再一起确认合适规格。',
      pageEyebrow: '兴耀香品',
      pageTitle: '香品目录',
      pageIntro: '浏览兴耀龙香与庙庆香品。所有款式均可订制，点击产品查看实物、适用场合与制作前需要确认的资料。',
      viewAll: '进入完整香品目录',
      backHome: '返回首页',
      catalogBack: '返回目录',
      items: [
        {
          no: '08',
          name: '8 尺龙香',
          en: '8 FT DRAGON INCENSE',
          type: '约 2.4 米 · 中型场地',
          text: '比例紧凑，保留完整龙首与彩绘香身，适合净高较有限的庙宇与庆典空间。',
          image: '/images/catalog-dragon-08ft-v23.webp',
          alt: '三柱八尺兴耀龙香在庙前以稳固支架直立展示',
          summary: '8 尺龙香兼顾仪式感与场地适应性。香身、龙首及固定支架的最终高度须按现场净高确认。',
          history: '标称 8 尺约为 2.4 米；实际成品、木芯与支架高度会因款式与安装方式略有差异。',
          uses: ['庙宇神诞与社区庆典', '净高较有限的户外或有棚空间', '多柱排列与成组敬奉'],
          choose: '请提供入口高度、摆放位置、数量和使用日期，并预留稳定支架及安全距离。',
        },
        {
          no: '12',
          name: '12 尺龙香',
          en: '12 FT DRAGON INCENSE',
          type: '约 3.7 米 · 庙庆常用',
          text: '高度与造型更有存在感，适合庙前主场、神诞与重要酬神仪式。',
          image: '/images/catalog-dragon-12ft-v22.webp',
          alt: '三柱正面展示的十二尺兴耀龙香与独立支架',
          summary: '12 尺规格适合希望龙香清楚成为仪式焦点，同时兼顾一般庙前场地与运输安排的项目。',
          history: '标称 12 尺约为 3.7 米。龙头位置、彩龙走势与底部固定结构会按现场条件配置。',
          uses: ['神诞、酬神与祈福仪式', '庙门前或庆典主场', '日间展示与夜间灯饰款'],
          choose: '确认场地净高、进场路线与电源位置；如需灯饰，请在订制时一并说明。',
        },
        {
          no: '16',
          name: '16 尺龙香',
          en: '16 FT DRAGON INCENSE',
          type: '约 4.9 米 · 大型庆典',
          text: '更长香身可呈现完整盘龙层次，适合空间开阔的大型庙庆与主坛前陈设。',
          image: '/images/catalog-dragon-16ft-v22.webp',
          alt: '三柱正面展示的十六尺兴耀龙香与独立支架',
          summary: '16 尺龙香以更高香身承载盘龙、祥云与火焰造型，视觉比例更庄严，也需要更完整的现场安装规划。',
          history: '标称 16 尺约为 4.9 米。成品运输、竖立方式和抗风固定都应在制作前确认。',
          uses: ['大型庙庆与神诞主香', '开阔庙埕和户外庆典', '需要远距离辨识度的仪式场地'],
          choose: '请提供现场照片、地面情况、净空范围与预计数量，以评估支架、运输和安装。',
        },
        {
          no: '18',
          name: '18 尺龙香',
          en: '18 FT DRAGON INCENSE',
          type: '约 5.5 米 · 高身主香',
          text: '高身比例带来庄严主视觉，适合大型仪式与具备充足净空的庙宇场地。',
          image: '/images/catalog-dragon-18ft-v22.webp',
          alt: '三柱正面展示的十八尺兴耀龙香与独立支架',
          summary: '18 尺龙香强调向上的气势与完整龙形，适合作为庆典主香。高身规格必须结合现场净高、风向和固定方式评估。',
          history: '标称 18 尺约为 5.5 米。实际高度、龙形比例与装饰配置以当次确认图和现场条件为准。',
          uses: ['大型神诞、法会与酬神庆典', '庙宇主入口或主坛前', '需要高身主视觉的户外仪式'],
          choose: '需较早确认制作期、运输路线、吊立或人力安排，并确保周边没有电线或低矮遮棚。',
        },
        {
          no: '21',
          name: '21 尺龙香',
          en: '21 FT DRAGON INCENSE',
          type: '约 6.4 米 · 高身规格',
          text: '高身龙香按庙宇净空、结构支撑与安装条件规划，颜色与盘龙造型均可订制。',
          image: '/images/catalog-dragon-21ft-v26.webp',
          alt: '庙宇夜间亮灯展示的三柱二十一尺兴耀龙香',
          summary: '21 尺龙香属于需要逐案确认的高身规格。最终造型比例、结构与安装方法均按现场条件规划。',
          history: '标称 21 尺约为 6.4 米；与其他规格一样，颜色、款式、结构和安装方法都可按场地订制。',
          uses: ['高净空的大型庙庆场地', '需要高身比例与远距视觉的项目', '具备安全安装范围的户外仪式'],
          choose: '查询时请先发送场地全景、净高、地面、周边电线、日期和数量，待确认后才安排制作。',
        },
        {
          no: '22',
          name: '22 尺龙香',
          en: '22 FT DRAGON INCENSE',
          type: '约 6.7 米 · 超高规格',
          text: '专为开阔庆典场地规划的超高龙香，需完整考虑运输、竖立与稳固。',
          image: '/images/catalog-dragon-22ft-v26.webp',
          alt: '庙宇前以三种彩龙造型展示的二十二尺兴耀龙香',
          summary: '22 尺龙香拥有更强的远距视觉效果，同时对场地、支架、风况和安装团队有更高要求。',
          history: '标称 22 尺约为 6.7 米；龙身比例、支架结构与现场竖立方法会按项目配置。',
          uses: ['大型庙庆、神诞与酬神仪式', '开阔户外主场与庙宇广场', '需要成组高身龙香的庆典'],
          choose: '必须先确认运输车辆可达、竖立范围、支架固定点、电线距离与当地天气条件。',
        },
        {
          no: '24',
          name: '24 尺龙香',
          en: '24 FT DRAGON INCENSE',
          type: '约 7.3 米 · 最大型项目',
          text: '适合具备充足净空和安装条件的大型庆典，属于需要提前规划的项目规格。',
          image: '/images/catalog-dragon-24ft-v26.webp',
          alt: '从低角度仰望三柱极高长身二十四尺兴耀龙香',
          summary: '24 尺龙香以大型仪式为前提，从香身制作、干燥、运输到现场竖立都需要充足准备时间。',
          history: '标称 24 尺约为 7.3 米；每批均按活动规模、场地条件与确认款式安排制作。',
          uses: ['大型庙会与重要庆典主香', '具备宽阔净空的户外场地', '需要强烈仪式视觉的特别项目'],
          choose: '请尽早提供活动日期与现场资料；制作安排须视数量、天气、运输和安装条件确认。',
        },
        {
          no: '桃香',
          name: '8 尺桃香',
          en: '8 FT PEACH INCENSE',
          type: '约 2.4 米 · 桃纹祝寿款',
          text: '以桃形彩绘与祝愿文字装饰香身，适合祝寿、神诞、祈福与酬神敬奉。',
          image: '/images/catalog-peach-incense-v25.webp',
          alt: '三柱八尺兴耀桃香与独立三角支架产品展示',
          summary: '8 尺桃香以长形香身配合桃纹与吉祥文字，保留传统大香的庄重比例，也可按庆典主题调整颜色、字样与数量。',
          history: '参考规格约 8 尺（2.4 米）。实际高度、桃纹排列、香身颜色与题字内容会在制作前逐项确认。',
          uses: ['神明圣诞与庙宇庆典', '祝寿、祈福与酬神敬奉', '需要吉祥文字主题的成组香品'],
          choose: '请提供所需尺数、颜色、祝愿文字、数量和日期；如有指定排版，可连同参考图一并发送。',
        },
        {
          no: '伯爷',
          name: '大二伯爷香',
          en: 'DA ER BO YE INCENSE',
          type: '立体彩塑 · 神诞敬奉',
          text: '以大伯爷、二伯爷立体彩塑与吉祥图案组成，可按庙宇主题订制人物、题字及配色。',
          image: '/images/catalog-da-er-bo-ye-incense-v21.webp',
          alt: '兴耀大二伯爷立体彩塑香产品展示',
          summary: '大二伯爷香结合可燃香体、立体彩塑人物、匾额与吉祥纹样，是为特定神诞和庙庆主题制作的仪式香品。',
          history: '人物、牌匾、底座与吉祥图案均按订单组合；整体尺数、结构和运输方式需配合摆放场地确认。',
          uses: ['大伯爷、二伯爷神诞庆典', '庙宇酬神与特别主题敬奉', '需要人物彩塑与题字的仪式陈设'],
          choose: '请发送庙宇主题、人物组合、文字内容、摆放位置、活动日期与数量，以确认造型和整体尺寸。',
        },
        {
          no: '伯爷',
          name: '大二伯爷香（长身款）',
          en: 'DA ER BO YE INCENSE · LONG-FORM STYLE',
          type: '长身立香 · 传统图案',
          text: '绿色长身香配合大二伯爷图案、桃纹与金色饰带，适合神诞、酬神与成组敬奉。',
          image: '/images/catalog-da-er-bo-ye-long-v25.webp',
          alt: '三柱直立的兴耀绿色长身大二伯爷香与独立支架',
          summary: '长身款大二伯爷香以三柱组合呈现，保留传统图案、桃纹与金色饰带；尺数、颜色、正面图案与排列均可按庙宇主题调整。',
          history: '参考照片为三柱长身组合。实际尺数、图案排列、题字、颜色与支架结构会在制作前按现场条件确认。',
          uses: ['大伯爷、二伯爷神诞庆典', '庙宇酬神与成组敬奉', '适合长身立香陈设的仪式场地'],
          choose: '请提供所需尺数、正面图案、题字、颜色、数量、摆放位置与活动日期，以确认制作和支架安排。',
        },
        {
          no: '龙凤',
          name: '龙凤喷水香',
          en: 'DRAGON & PHOENIX WATER-SPRAY INCENSE',
          type: '大型订制 · 龙凤喷水组合',
          text: '高身龙凤香结合水池与喷水效果，为大型庙庆打造更具层次的主视觉。',
          image: '/images/catalog-dragon-phoenix-fountain-v21.webp',
          alt: '兴耀龙凤喷水香在庙宇前的完整产品展示',
          summary: '龙凤喷水香以高身龙凤彩塑香配合水池、管线与喷水装置，适合希望仪式主景兼具动态水景效果的大型庆典。',
          history: '参考作品约 22 尺；实际尺数、龙凤组合、配色、水池、泵浦、电源与支架均按现场条件订制。',
          uses: ['大型神诞、庙庆与酬神仪式', '具备开阔净空的庙埕或户外主场', '需要龙凤主题与动态水景的庆典'],
          choose: '需先确认场地净高、地面、电源、供排水、安全距离、运输路线与安装时间，再规划完整组合。',
        },
        {
          no: '批发',
          name: '小香与常用香品',
          en: 'SMALL INCENSE · WHOLESALE SUPPLY',
          type: '日常敬香 · 批发供应',
          text: '提供小香、线香、盘香及其他常用庙用香品，可按数量查询批发与配货安排。',
          image: '/images/catalog-small-incense-wholesale-v27.webp',
          alt: '兴耀小香线香盘香与批发香品的工坊陈列',
          summary: '除大型订制龙香外，兴耀也供应日常敬香与常用庙用香品，包括小香、线香及盘香，可按需求查询数量与批发安排。',
          history: '实际供应款式、规格、包装与库存会随批次调整；目录图片用于展示香品类别，订购前请通过 WhatsApp 确认。',
          uses: ['庙宇日常敬香与补货', '家庭祭祀与节庆使用', '商家、庙宇及团体批发采购'],
          choose: '请发送所需香品类别、尺寸、包装、数量和取货日期，我们会回复当时可供应的款式与批发安排。',
        },
      ],
    },
    craft: {
      label: '制香之道',
      title: '一双手，\n把龙塑进香里。',
      body: '由香身到龙鳞，每一道都讲究比例、结构与耐心。',
      steps: [
        { no: '01', title: '调香', text: '挑选并调配香材', icon: Sparkles },
        { no: '02', title: '成柱', text: '稳固香身与尺寸', icon: Hand },
        { no: '03', title: '塑龙', text: '手工塑出龙首龙鳞', icon: Brush },
        { no: '04', title: '阴干', text: '耐心检查再出厂', icon: Wind },
      ],
      imageAlt: '兴耀工坊师傅以双手把彩色龙鳞塑在大型龙香上',
    },
    story: {
      label: '三十余年传承 · 兴耀企业',
      title: '三十余年，\n让龙香手艺继续传下去。',
      body: '兴耀企业扎根朱湖区（Kampung Chuah）三十余年，专注手工龙香与庙庆用香。从调香、成柱、塑龙到彩绘，每一道工序都靠多年累积的经验、手感与耐心完成。新版标志延续流线龙与香烟的轮廓，也象征我们把这门传统手艺认真传下去。',
      quote: '龙随烟起，香承心意。',
      markAlt: '兴耀企业新版龙香标志',
    },
    guides: {
      label: '龙香资料',
      title: '从用途、尺寸到现场，\n先了解再订制。',
      intro: '不同庙宇净高、活动规模与安装条件，需要不同龙香规格。以下资料说明兴耀的制作方式、尺寸选择与庙庆订制须知。',
      read: '阅读完整资料',
      items: [
        {
          url: '/malaysia-dragon-incense/',
          meta: '马来西亚龙香',
          title: '什么是手工龙香？',
          text: '了解龙香的香身、手工塑龙、彩绘与燃点方式，以及兴耀企业在朱湖区的三十余年制作经验。',
        },
        {
          url: '/dragon-incense-size-guide/',
          meta: '8 尺至 24 尺',
          title: '龙香尺寸怎样选？',
          text: '对照 8、12、16、18、21、22 与 24 尺的约略高度、适用场地，以及订制前需要准备的现场资料。',
        },
        {
          url: '/temple-festival-incense-customisation/',
          meta: '庙庆与神诞',
          title: '庙庆龙香可以订制什么？',
          text: '从尺数、颜色、龙形、题字到灯饰，说明查询时应提供的日期、数量、净高与进场条件。',
        },
        {
          url: '/temple-incense-products/',
          meta: '寺庙用香目录',
          title: '桃香、大二伯爷香有什么不同？',
          text: '认识 8 尺桃香、大二伯爷香、龙凤喷水香，以及小香、线香与盘香批发供应。',
        },
        {
          url: '/festival-dragon-incense/',
          meta: '天公诞 · 九皇爷诞',
          title: '节庆龙香要多早订制？',
          text: '天公诞、九皇爷诞与各神明千秋的龙香用途，以及节庆前订制时间建议。',
        },
        {
          url: '/dragon-incense-price-guide/',
          meta: '报价参考',
          title: '龙香价格怎样计算？',
          text: '尺数、造型、颜色、灯饰、数量与运输如何影响报价，以及如何快速取得准确报价。',
        },
        {
          url: '/24-feet-dragon-joss-stick/',
          meta: '21尺 · 24尺大龙香',
          title: '24尺大型龙香怎样订制？',
          text: '21尺、22尺与24尺超高规格大龙香（24 Feet Dragon Joss Stick）场地与吊装须知。',
        },
        {
          url: '/temple-projects/',
          meta: '庙宇真实案例',
          title: '全马庙宇实景安装案例库',
          text: '查看朱湖龙头宫、关帝庙、三保公宝诞等全马真实龙香上架记录。',
        },
        {
          url: '/about-heng-yau/',
          meta: '三十余年朱湖工坊',
          title: '关于兴耀企业制香厂',
          text: '认识兴耀企业三十余年传统制香历史、工艺坚持与全马服务网络。',
        },
        {
          url: '/dragon-joss-stick-manufacturer-malaysia/',
          meta: 'ENGLISH GUIDE',
          title: 'Dragon Joss Stick Manufacturer Malaysia',
          text: 'Official English guide to Heng Yau Enterprise 8 ft to 24 ft handmade giant dragon joss sticks.',
        },
        {
          url: '/pengilang-dupa-naga-malaysia/',
          meta: 'BAHASA MELAYU',
          title: 'Pengilang Dupa Naga Malaysia',
          text: 'Kilang colok naga tradisional 8 hingga 24 kaki di Kampung Chuah, Port Dickson.',
        },
      ],
    },
    faq: {
      label: '常见问题',
      title: '订制龙香前，\n先确认这些。',
      intro: '以下是庙宇与庆典单位查询时最常确认的资料。',
      items: [
        { question: '什么是龙香？', answer: '龙香（又称大龙香、高身龙香，英文 Dragon Incense / Dragon Joss Stick，马来文 Colok Naga）以可燃香粉制成粗长香身，再沿香身手工塑制龙首、龙鳞、火焰与祥云。顶端燃点后会持续冒烟并留下香灰。' },
        { question: '龙香适合哪些场合？', answer: '龙香常用于天公诞（拜天公）、九皇爷诞、观音诞、大伯爷与二伯爷千秋、中元普度、庙庆、神诞、酬神与祈福祭祀。具体尺寸、数量与造型应按现场净高和活动规模确认。' },
        { question: '有哪些龙香尺寸？', answer: '兴耀企业提供 8 尺（约 2.4 米）、12 尺（约 3.7 米）、16 尺（约 4.9 米）、18 尺（约 5.5 米）、21 尺（约 6.4 米）、22 尺（约 6.7 米）与 24 尺（约 7.3 米）手工龙香，以及 8 尺桃香、大二伯爷香、龙凤喷水香与小香批发。标称尺数为约略规格，实际成品、木芯与支架高度会按款式与安装方式确认。' },
        { question: '颜色、造型与 LED 灯饰可以订制吗？', answer: '可以。大型龙香可按场地、尺数、颜色、盘龙造型、庙名题字与夜间 LED 亮灯需求订制；最终方案仍需配合结构、安全距离与现场条件。' },
        { question: '订制龙香需要提供什么资料？', answer: '请通过 WhatsApp 发送庙宇或场地照片、净高、地面情况、周边电线、所需日期、尺寸与数量，再确认制作、运输与安装安排。' },
        { question: '马来西亚哪里可以订制手工龙香？支援哪些州属？', answer: '兴耀企业位于森美兰州波德申朱湖区（Kampung Chuah），拥有三十余年手工龙香制作经验，接受森美兰、雪隆（吉隆坡、雪兰莪）、马六甲、柔佛、霹雳、槟城及全马各地庙宇与庆典单位查询订制。欢迎通过 WhatsApp 016-363 3329 联系。' },
      ],
    },
    facebook: {
      label: '作品相册',
      title: '兴耀龙香作品',
      previous: '上一组照片',
      next: '下一组照片',
      enlarge: '放大查看',
      close: '关闭相册',
      position: '第 {current} / {total} 张',
      items: [
        '庙宇前迎着云层竖立的彩绘龙香',
        '工坊中完成造型、准备安装的龙香',
        '户外整齐排列的彩绘龙香',
        '庆典场地整批排列的大型龙香',
        '夜间庙庆中成排亮灯的龙香',
        '庙庆现场点亮的高身龙香',
      ],
      meta: [
        'PORT DICKSON · 庙前安香',
        '朱湖区 · 工坊制作',
        '森美兰 · 龙香成品',
        '森美兰 · 庆典准备',
        '庙庆记录 · 夜间灯饰',
        '庙庆现场 · 点灯仪式',
      ],
    },
    ceremony: {
      label: '香火成景',
      title: '为重要日子，\n立一柱庄严龙香。',
      action: '询问龙香规格',
      imageAlt: '庙宇庆典中的大型龙香',
    },
    contact: {
      label: '直接查询',
      title: '把场地与日期，\n交给我们确认。',
      body: '查询龙香时，请发送庙宇现场、所需尺数、数量与使用日期。兴耀会从 WhatsApp 回复制作与安排。',
      button: 'WhatsApp 查询',
      whatsappMeta: '016-363 3329',
      facebookButton: 'Facebook 专页',
      facebookMeta: '查看更多作品记录',
      addressLabel: '工坊地址',
      address: 'Lot 455A, Stor (SKLC A21/5), 朱湖区（Kampung Chuah）, 71960 Port Dickson, Negeri Sembilan',
      mapAction: '打开地图',
      emailLabel: '电邮',
      email: 'sainem38@gmail.com',
      prompt: '您好，我想查询兴耀企业的龙香／寺庙用香。',
      aria: '通过 WhatsApp 联络兴耀企业',
      facebookAria: '通过 Facebook 联络兴耀企业',
    },
    footer: {
      descriptor: '龙香 · 寺庙用香 · 传统制香',
      rights: '兴耀企业 Heng Yau Enterprise',
      top: '回到顶部',
    },
  },
  en: {
    nav: { aria: 'Main navigation', dragon: 'Dragon Incense', products: 'Catalogue', craft: 'Craft', story: 'Brand', contact: 'Contact' },
    header: { homeLabel: 'Return to the Heng Yau Enterprise homepage', menuLabel: 'Open or close menu', facebookLabel: 'Visit Heng Yau Enterprise on Facebook', descriptor: 'HENG YAU ENTERPRISE · DRAGON INCENSE' },
    hero: {
      kicker: 'HENG YAU ENTERPRISE · OVER 30 YEARS OF CRAFT',
      title: 'Handmade dragon incense in Malaysia.',
      accent: 'Custom-made for temple festivals.',
      text: 'The dragon rises and the incense tradition continues. Heng Yau makes monumental dragon incense by hand for deity birthdays, temple festivals, thanksgiving rites and important ceremonies.',
      primary: 'Discover dragon incense',
      secondary: 'Contact on WhatsApp',
      note: 'Sizes · Styles · Temple orders',
      imageAlt: 'Heng Yau LED-lit monumental dragon incense at night',
      productLabel: 'Dragon Incense',
      productEn: '龙香',
      scroll: 'Explore',
    },
    ribbon: ['Dragon incense', 'Temple incense', 'Sculpted by hand', 'Heng Yau Enterprise', 'Living tradition'],
    proof: [
      { value: '30+', label: 'Years of incense-making experience' },
      { value: '8–24 FT', label: 'Custom dragon incense sizes' },
      { value: 'KAMPUNG CHUAH', label: 'Local workshop in Port Dickson' },
    ],
    dragon: {
      label: 'Our signature',
      title: 'Incense first.\nThen the dragon takes form.',
      body: 'The rough red body is pressed from burnable incense powder, with an exposed lighting end that turns to ash. Dragons, flames and clouds are attached by hand only along part of the surface, keeping the incense itself unmistakable.',
      tags: ['Temple festivals', 'Multiple heights', 'Hand sculpted'],
      craftAlt: 'Long dragon incense poles laid across a working workshop',
      ceremonyAlt: 'Monumental dragon incense at a temple',
      stamp: 'Our\nsignature',
    },
    products: {
      label: 'Incense catalogue',
      title: 'Begin with the incense.\nDiscover the meaning.',
      intro: 'Every item can be customised for the venue, height, colour, sculpture and lighting. Open a product for its uses and ordering details.',
      explore: 'Read full introduction',
      enquire: 'WhatsApp enquiry',
      dialogClose: 'Close introduction',
      historyLabel: 'Size notes',
      usesLabel: 'Suitable occasions',
      chooseLabel: 'Before ordering',
      galleryLabel: 'Enlarge product view',
      contactLabel: 'Not sure which height fits?',
      contactText: 'Send us venue photographs, clear height, event date and quantity so the suitable size can be confirmed.',
      pageEyebrow: 'Heng Yau incense',
      pageTitle: 'Incense Catalogue',
      pageIntro: 'Browse Heng Yau dragon incense and ceremonial offerings. Every design can be customised; open a product for its real view, suitable occasions and ordering details.',
      viewAll: 'Open the full catalogue',
      backHome: 'Back to homepage',
      catalogBack: 'Back to catalogue',
      items: [
        {
          no: '08',
          name: '8 ft Dragon Incense',
          en: '8 尺龙香',
          type: 'Approx. 2.4 m · Medium venues',
          text: 'A compact proportion with a complete dragon head and painted incense body for temples with more limited clear height.',
          image: '/images/catalog-dragon-08ft-v23.webp',
          alt: 'Three eight-foot Heng Yau dragon incense pieces standing securely in a temple forecourt',
          summary: 'The 8 ft format balances ceremonial presence with easier venue planning. Final incense, core and support height must still be checked against the actual site.',
          history: 'The nominal 8 ft height is about 2.4 metres. The finished product, timber core and stand may vary slightly with the selected design and installation method.',
          uses: ['Temple birthdays and community festivals', 'Outdoor or sheltered spaces with lower clearance', 'Grouped or multi-piece offerings'],
          choose: 'Share the entrance height, intended position, quantity and event date, and allow room for a stable support and safe clearance.',
        },
        {
          no: '12',
          name: '12 ft Dragon Incense',
          en: '12 尺龙香',
          type: 'Approx. 3.7 m · Popular festival size',
          text: 'A stronger ceremonial presence for temple forecourts, deity celebrations and important thanksgiving rites.',
          image: '/images/catalog-dragon-12ft-v22.webp',
          alt: 'Three front-facing twelve-foot Heng Yau dragon incense pieces on individual stands',
          summary: 'The 12 ft format creates a clear focal point while remaining practical for many temple entrance spaces and transport arrangements.',
          history: 'The nominal 12 ft height is about 3.7 metres. Dragon placement, colour flow and base support are configured for the venue.',
          uses: ['Deity birthdays, thanksgiving and blessing ceremonies', 'Temple entrances and main festival areas', 'Daytime presentation or illuminated night designs'],
          choose: 'Confirm clear height, access route and power location. Mention any lighting requirement when making the enquiry.',
        },
        {
          no: '16',
          name: '16 ft Dragon Incense',
          en: '16 尺龙香',
          type: 'Approx. 4.9 m · Large festivals',
          text: 'A taller incense body provides more room for the coiling dragon and suits large temple festivals in open settings.',
          image: '/images/catalog-dragon-16ft-v22.webp',
          alt: 'Three front-facing sixteen-foot Heng Yau dragon incense pieces on individual stands',
          summary: 'The 16 ft format carries a fuller dragon, cloud and flame composition and requires a more complete installation plan.',
          history: 'The nominal 16 ft height is about 4.9 metres. Transport, lifting method and wind-resistant support should be settled before production.',
          uses: ['Large temple festivals and principal offerings', 'Open forecourts and outdoor celebrations', 'Venues needing strong visibility from a distance'],
          choose: 'Send venue photographs, ground conditions, clear space and quantity so transport, stands and installation can be assessed.',
        },
        {
          no: '18',
          name: '18 ft Dragon Incense',
          en: '18 尺龙香',
          type: 'Approx. 5.5 m · Tall principal offering',
          text: 'A tall, dignified centrepiece for major ceremonies and temple venues with generous clear height.',
          image: '/images/catalog-dragon-18ft-v22.webp',
          alt: 'Three front-facing eighteen-foot Heng Yau dragon incense pieces on individual stands',
          summary: 'The 18 ft format has a strong vertical silhouette and suits a principal festival offering. Height, wind and anchoring must be assessed together.',
          history: 'The nominal 18 ft height is about 5.5 metres. Final dimensions, dragon proportions and decoration depend on the confirmed venue and order.',
          uses: ['Major deity celebrations and thanksgiving festivals', 'Temple entrances and principal ceremonial areas', 'Outdoor events requiring a tall visual anchor'],
          choose: 'Plan production time, transport route and lifting arrangements early, with adequate distance from overhead wires and low shelters.',
        },
        {
          no: '21',
          name: '21 ft Dragon Incense',
          en: '21 尺龙香',
          type: 'Approx. 6.4 m · Tall format',
          text: 'A tall dragon incense planned around venue clearance and support, with custom colours and sculptural details available.',
          image: '/images/catalog-dragon-21ft-v26.webp',
          alt: 'Three illuminated twenty-one-foot Heng Yau dragon incense pieces displayed at a temple at night',
          summary: 'The 21 ft dragon incense is a tall format assessed per project. Its proportions, structure and installation method are planned around the actual site.',
          history: 'The nominal 21 ft height is about 6.4 metres. Like every size, its colour, design, structure and installation method can be customised for the venue.',
          uses: ['Large temple grounds with generous clearance', 'Projects needing a tall profile and long-distance presence', 'Outdoor ceremonies with a safe installation zone'],
          choose: 'First send a wide venue view, clear height, ground condition, nearby wires, event date and quantity for assessment.',
        },
        {
          no: '22',
          name: '22 ft Dragon Incense',
          en: '22 尺龙香',
          type: 'Approx. 6.7 m · Extra-tall format',
          text: 'An extra-tall offering planned for open festival grounds with proper transport, lifting and support.',
          image: '/images/catalog-dragon-22ft-v26.webp',
          alt: 'Three twenty-two-foot Heng Yau dragon incense pieces in distinct colours at a temple',
          summary: 'The 22 ft format creates a powerful long-distance presence and places greater demands on the venue, stands, wind planning and installation team.',
          history: 'The nominal 22 ft height is about 6.7 metres. Dragon proportions, support structure and on-site raising method are configured for each project.',
          uses: ['Large temple festivals and thanksgiving rites', 'Open outdoor courts and temple grounds', 'Celebrations using several tall dragon incense offerings'],
          choose: 'Confirm vehicle access, lifting zone, anchor points, distance from wires and expected weather before production.',
        },
        {
          no: '24',
          name: '24 ft Dragon Incense',
          en: '24 尺龙香',
          type: 'Approx. 7.3 m · Largest projects',
          text: 'A project-scale offering for events with extensive clear space and enough time for production and installation planning.',
          image: '/images/catalog-dragon-24ft-v26.webp',
          alt: 'Low-angle view of three exceptionally tall and slender twenty-four-foot Heng Yau dragon incense pieces',
          summary: 'The 24 ft format is planned as a large ceremonial project, with adequate lead time required for forming, drying, transport and raising on site.',
          history: 'The nominal 24 ft height is about 7.3 metres. Each order is planned around the ceremony scale, venue conditions and confirmed design.',
          uses: ['Major temple festivals and principal offerings', 'Outdoor venues with extensive clear space', 'Special projects requiring a strong ceremonial landmark'],
          choose: 'Share the event date and complete venue information early. Availability depends on quantity, weather, transport and installation conditions.',
        },
        {
          no: 'PEACH',
          name: '8 ft Peach Incense',
          en: '8 尺桃香',
          type: 'Approx. 2.4 m · Longevity motif',
          text: 'Peach motifs and auspicious lettering decorate the incense body for birthdays, blessings, thanksgiving and deity celebrations.',
          image: '/images/catalog-peach-incense-v25.webp',
          alt: 'Three eight-foot Heng Yau peach incense offerings on individual triangular stands',
          summary: 'The 8 ft peach incense combines a traditional long incense body with peach motifs and auspicious lettering. Colour, wording and quantity can follow the celebration theme.',
          history: 'The reference size is about 8 ft (2.4 metres). Final height, peach arrangement, body colour and written message are confirmed before production.',
          uses: ['Deity birthdays and temple celebrations', 'Longevity, blessing and thanksgiving offerings', 'Grouped offerings with an auspicious message'],
          choose: 'Share the required height, colour, wording, quantity and event date. A layout reference can also be sent with the enquiry.',
        },
        {
          no: 'DEITY',
          name: 'Da Er Bo Ye Incense',
          en: '大二伯爷香',
          type: 'Sculpted figures · Deity celebration',
          text: 'A sculptural incense set featuring Da Bo Ye and Er Bo Ye figures, with panels, wording and colours customised for the temple.',
          image: '/images/catalog-da-er-bo-ye-incense-v21.webp',
          alt: 'Heng Yau Da Er Bo Ye sculptural incense product view',
          summary: 'Da Er Bo Ye incense combines burnable incense forms with sculpted figures, plaques and auspicious motifs for a specific temple or deity celebration.',
          history: 'Figures, plaques, base and auspicious motifs are configured for each order. Overall dimensions, structure and transport are confirmed against the venue.',
          uses: ['Da Bo Ye and Er Bo Ye deity celebrations', 'Temple thanksgiving and themed ceremonial offerings', 'Displays requiring sculpted figures and dedicated wording'],
          choose: 'Send the temple theme, figure combination, exact wording, display position, event date and quantity so the form and dimensions can be confirmed.',
        },
        {
          no: 'DEITY',
          name: 'Da Er Bo Ye Incense — Long-Form Style',
          en: '大二伯爷香（长身款）',
          type: 'Long-form incense · Traditional motifs',
          text: 'Green long-form incense with Da Er Bo Ye panels, peach motifs and gold bands for deity celebrations, thanksgiving rites and grouped offerings.',
          image: '/images/catalog-da-er-bo-ye-long-v25.webp',
          alt: 'Three upright green long-form Heng Yau Da Er Bo Ye incense pieces on individual stands',
          summary: 'This long-form Da Er Bo Ye incense is presented as a three-piece set with traditional panels, peach motifs and gold bands. Height, colour, front artwork and arrangement can follow the temple theme.',
          history: 'The reference is a three-piece long-form set. Final height, panel layout, wording, colour and support structure are confirmed for the actual venue before production.',
          uses: ['Da Bo Ye and Er Bo Ye deity celebrations', 'Temple thanksgiving and grouped offerings', 'Ceremonial venues suited to long upright incense'],
          choose: 'Share the required height, front artwork, wording, colour, quantity, display position and event date so production and supports can be planned.',
        },
        {
          no: 'D&P',
          name: 'Dragon & Phoenix Water-Spray Incense',
          en: '龙凤喷水香',
          type: 'Large custom set · Water-spray feature',
          text: 'Tall dragon-and-phoenix incense works with a basin and water-spray system to create a dynamic centrepiece for major festivals.',
          image: '/images/catalog-dragon-phoenix-fountain-v21.webp',
          alt: 'Complete Heng Yau dragon and phoenix water-spray incense display at a temple',
          summary: 'This design combines tall dragon-and-phoenix sculptural incense with a basin, pipework and water feature for ceremonies needing a more dynamic principal display.',
          history: 'The reference work is about 22 ft. Height, dragon-and-phoenix arrangement, colours, basin, pump, power and supports are all customised to the site.',
          uses: ['Major deity birthdays, temple festivals and thanksgiving rites', 'Open temple forecourts and outdoor ceremonial grounds', 'Celebrations requiring a dragon-and-phoenix water feature'],
          choose: 'Clear height, ground, power, water supply and drainage, safe clearance, transport route and installation time must be checked before the full set is planned.',
        },
        {
          no: 'WHOLESALE',
          name: 'Small Incense & Everyday Incense',
          en: '小香与常用香品',
          type: 'Daily offerings · Wholesale supply',
          text: 'Small joss sticks, incense sticks, spiral incense and other everyday temple incense are available for quantity and wholesale enquiries.',
          image: '/images/catalog-small-incense-wholesale-v27.webp',
          alt: 'Heng Yau small joss sticks spiral incense and wholesale incense supplies arranged in the workshop',
          summary: 'Alongside large custom dragon incense, Heng Yau supplies small and everyday temple incense, including joss sticks, incense sticks and spiral incense, with quantity and wholesale arrangements available on enquiry.',
          history: 'Available designs, sizes, packaging and stock may change between batches. The photograph represents the product categories; please confirm current supply by WhatsApp before ordering.',
          uses: ['Daily temple offerings and restocking', 'Household worship and festival use', 'Wholesale purchasing for shops, temples and organisations'],
          choose: 'Send the required incense category, size, packaging, quantity and collection date so current products and wholesale arrangements can be confirmed.',
        },
      ],
    },
    craft: {
      label: 'Our craft',
      title: 'Made by hand,\nthe dragon enters the incense.',
      body: 'From the incense body to every dragon scale, proportion, structure and patience matter.',
      steps: [
        { no: '01', title: 'Blend', text: 'Prepare the incense materials', icon: Sparkles },
        { no: '02', title: 'Form', text: 'Form the incense body to size', icon: Hand },
        { no: '03', title: 'Sculpt', text: 'Shape the dragon by hand', icon: Brush },
        { no: '04', title: 'Dry', text: 'Rest, inspect and finish', icon: Wind },
      ],
      imageAlt: 'Heng Yau artisan hands sculpting colourful dragon scales onto monumental incense',
    },
    story: {
      label: 'OVER 30 YEARS OF CRAFT · HENG YAU',
      title: '30+ years,\ncarrying the craft forward.',
      body: 'For more than 30 years, Heng Yau Enterprise has been rooted in Kampung Chuah, specialising in handmade dragon incense and ceremonial incense. From blending and forming to sculpting and painting, every stage depends on experience, practised hands and patience. Our renewed mark carries forward the flowing dragon and rising smoke, symbolising our commitment to continue this traditional craft.',
      quote: 'The dragon follows the smoke; incense carries the heart.',
      markAlt: 'Heng Yau Enterprise dragon incense logo',
    },
    guides: {
      label: 'Dragon incense guides',
      title: 'Understand the use, size and site\nbefore placing an order.',
      intro: 'Every temple has different clear height, event scale and installation conditions. These guides explain Heng Yau’s making process, size selection and the information needed for a festival order.',
      read: 'Read the full guide',
      items: [
        {
          url: '/malaysia-dragon-incense/',
          meta: 'DRAGON INCENSE IN MALAYSIA',
          title: 'What is handmade dragon incense?',
          text: 'Learn about the incense body, hand-sculpted dragon, painted finish and lighting method, together with Heng Yau’s 30+ years of work in Kampung Chuah.',
        },
        {
          url: '/dragon-incense-size-guide/',
          meta: '8 FT TO 24 FT',
          title: 'How do you choose the right size?',
          text: 'Compare the approximate height and suitable settings for 8, 12, 16, 18, 21, 22 and 24 ft dragon incense, plus the site details needed before ordering.',
        },
        {
          url: '/temple-festival-incense-customisation/',
          meta: 'TEMPLE FESTIVALS & DEITY BIRTHDAYS',
          title: 'What can be customised?',
          text: 'From height, colour, dragon form and wording to lighting, see what dates, quantities, clear height and access details to send with an enquiry.',
        },
        {
          url: '/temple-incense-products/',
          meta: 'TEMPLE INCENSE CATALOGUE',
          title: 'Peach and Da Er Bo Ye incense',
          text: 'Explore 8 ft peach incense, Da Er Bo Ye incense, dragon-and-phoenix water-spray incense and wholesale everyday temple incense.',
        },
        {
          url: '/festival-dragon-incense/',
          meta: 'JADE EMPEROR · NINE EMPEROR GODS',
          title: 'When to order festival incense?',
          text: 'How dragon incense is used for the Jade Emperor’s Birthday, the Nine Emperor Gods Festival and deity birthdays, and how early to plan.',
        },
        {
          url: '/dragon-incense-price-guide/',
          meta: 'QUOTATION GUIDE',
          title: 'How is dragon incense priced?',
          text: 'See how height, design, colour, lighting, quantity and transport affect a quotation, and what to send for an accurate quote.',
        },
      ],
    },
    faq: {
      label: 'Frequently asked questions',
      title: 'What to confirm\nbefore ordering dragon incense.',
      intro: 'These are the details temples and event organisers most often confirm before a custom order.',
      items: [
        { question: 'What is dragon incense?', answer: 'Dragon incense begins with a thick, long body made from burnable incense powder. Dragon heads, scales, flames and clouds are then formed by hand along the body. Once lit at the top, it continues to smoke and leave incense ash.' },
        { question: 'Which occasions use dragon incense?', answer: 'Dragon incense is commonly used for temple festivals, deity birthdays, thanksgiving rites, blessings and important worship ceremonies. The size, quantity and design should match the venue’s clear height and the scale of the event.' },
        { question: 'Which dragon incense sizes are available?', answer: 'Heng Yau accepts enquiries for 8, 12, 16, 18, 21, 22 and 24 ft dragon incense. These are approximate nominal sizes; final incense, core and support height depend on the design and installation method.' },
        { question: 'Can the colour, form and lights be customised?', answer: 'Yes. Monumental incense can be planned around the venue, height, colour, form, wording and lighting requirements. The final design must also suit structural needs, safe clearance and site conditions.' },
        { question: 'What information is needed for an order?', answer: 'Send photographs of the temple or venue, clear height, ground conditions, nearby power lines, required date, preferred size and quantity by WhatsApp. Production, transport and installation can then be confirmed.' },
        { question: 'Where can I order handmade dragon incense in Malaysia?', answer: 'Heng Yau Enterprise is based in Kampung Chuah, Port Dickson, Negeri Sembilan and has more than 30 years of dragon-incense making experience. Enquire about custom festival incense by WhatsApp at 016-363 3329.' },
      ],
    },
    facebook: {
      label: 'Works album',
      title: 'Heng Yau Dragon Incense Works',
      previous: 'Previous photographs',
      next: 'Next photographs',
      enlarge: 'Open larger view',
      close: 'Close album',
      position: 'Photograph {current} of {total}',
      items: [
        'Painted dragon incense standing outside a temple beneath the clouds',
        'Dragon incense completed in the workshop and ready for installation',
        'Painted dragon incense arranged outdoors',
        'A large ceremonial field filled with dragon incense',
        'Rows of illuminated dragon incense at a night festival',
        'Tall illuminated dragon incense at a temple celebration',
      ],
      meta: [
        'PORT DICKSON · TEMPLE INSTALLATION',
        'KAMPUNG CHUAH · WORKSHOP CRAFT',
        'NEGERI SEMBILAN · FINISHED WORKS',
        'NEGERI SEMBILAN · FESTIVAL PREPARATION',
        'FESTIVAL RECORD · NIGHT LIGHTS',
        'TEMPLE FESTIVAL · LIGHTING CEREMONY',
      ],
    },
    ceremony: {
      label: 'A ceremonial presence',
      title: 'For an important day,\nraise a remarkable offering.',
      action: 'Ask about dragon incense',
      imageAlt: 'Monumental dragon incense at a temple celebration',
    },
    contact: {
      label: 'Enquiries',
      title: 'Share the venue\nand required date.',
      body: 'For a dragon incense enquiry, send the temple site, preferred height, quantity and event date. Heng Yau will respond through WhatsApp.',
      button: 'Enquire on WhatsApp',
      whatsappMeta: '016-363 3329',
      facebookButton: 'Facebook page',
      facebookMeta: 'Browse more work records',
      addressLabel: 'Workshop address',
      address: 'Lot 455A, Stor (SKLC A21/5), Kampung Chuah, 71960 Port Dickson, Negeri Sembilan',
      mapAction: 'Open map',
      emailLabel: 'Email',
      email: 'sainem38@gmail.com',
      prompt: 'Hello, I would like to enquire about dragon incense or temple incense from Heng Yau Enterprise.',
      aria: 'Contact Heng Yau Enterprise on WhatsApp',
      facebookAria: 'Contact Heng Yau Enterprise on Facebook',
    },
    footer: {
      descriptor: 'Dragon incense · Temple incense · Traditional craft',
      rights: 'Heng Yau Enterprise',
      top: 'Back to top',
    },
  },
} as const

const t = computed(() => copy[locale.value])
const isMobileViewport = computed(() => viewportWidth.value !== null && viewportWidth.value <= 820)
const isNarrowViewport = computed(() => viewportWidth.value !== null && viewportWidth.value <= 590)
const selectedProduct = computed(() => (
  selectedProductIndex.value === null
    ? null
    : t.value.products.items[selectedProductIndex.value]
))
const isNumericProductNo = (value: string) => /^\d+$/.test(value)
const selectedPhoto = computed(() => (
  standalonePhoto.value
    ? { image: standalonePhoto.value.image }
    : selectedPhotoIndex.value === null
      ? null
      : facebookPhotos[selectedPhotoIndex.value]
))
const selectedPhotoAlt = computed(() => (
  standalonePhoto.value?.alt
    ?? (selectedPhotoIndex.value === null
      ? ''
      : (locale.value === 'zh'
          ? facebookPhotos[selectedPhotoIndex.value]?.zhTitle
          : facebookPhotos[selectedPhotoIndex.value]?.enTitle) ?? '')
))
const selectedPhotoMeta = computed(() => standalonePhoto.value?.meta
  ?? (selectedPhotoIndex.value === null
    ? ''
    : (locale.value === 'zh'
        ? facebookPhotos[selectedPhotoIndex.value]?.zhMeta
        : facebookPhotos[selectedPhotoIndex.value]?.enMeta) ?? ''))

const filteredProducts = computed(() => t.value.products.items
  .map((item, originalIndex) => ({ ...item, originalIndex }))
  .filter((item) => {
    if (productFilter.value === 'all') return true
    if (productFilter.value === 'standard') return ['08', '12', '16', '18'].includes(item.no)
    if (productFilter.value === 'giant') return ['21', '22', '24'].includes(item.no)
    return !/^\d+$/.test(item.no)
  }))
const selectedPhotoPosition = computed(() => standalonePhoto.value
  ? ''
  : t.value.facebook.position
      .replace('{current}', String((selectedPhotoIndex.value ?? 0) + 1))
      .replace('{total}', String(facebookPhotos.length)))

const whatsappUrl = computed(() => {
  const number = String(runtimeConfig.public.whatsappNumber || '').replace(/\D/g, '')
  const base = number ? `https://wa.me/${number}` : 'https://api.whatsapp.com/send'
  return `${base}?text=${encodeURIComponent(t.value.contact.prompt)}`
})

const switchLanguage = () => {
  locale.value = locale.value === 'zh' ? 'en' : 'zh'
  document.documentElement.lang = locale.value === 'zh' ? 'zh-Hans' : 'en'
  menuOpen.value = false
}

const scrollAlbumTo = (index: number, behavior: ScrollBehavior = 'smooth') => {
  const track = albumTrack.value
  const cards = track?.querySelectorAll<HTMLElement>('.facebook-photo')
  const card = cards?.[index]
  if (!track || !card) return

  const left = card.getBoundingClientRect().left - track.getBoundingClientRect().left + track.scrollLeft
  track.scrollTo({
    left: Math.min(Math.max(left, 0), track.scrollWidth - track.clientWidth),
    behavior,
  })
  albumActiveIndex.value = index
}

const scrollAlbum = (direction: -1 | 1) => {
  const nextIndex = (
    albumActiveIndex.value + direction + facebookPhotos.length
  ) % facebookPhotos.length
  scrollAlbumTo(nextIndex)
}

const syncAlbumIndex = () => {
  if (albumScrollFrame !== null) cancelAnimationFrame(albumScrollFrame)
  albumScrollFrame = requestAnimationFrame(() => {
    const track = albumTrack.value
    const cards = track?.querySelectorAll<HTMLElement>('.facebook-photo')
    if (!track || !cards?.length) return

    const trackCenter = track.getBoundingClientRect().left + track.clientWidth / 2
    let nearestIndex = 0
    let nearestDistance = Number.POSITIVE_INFINITY

    cards.forEach((card, index) => {
      const rect = card.getBoundingClientRect()
      const distance = Math.abs(rect.left + rect.width / 2 - trackCenter)
      if (distance < nearestDistance) {
        nearestDistance = distance
        nearestIndex = index
      }
    })

    albumActiveIndex.value = nearestIndex
    albumScrollFrame = null
  })
}

const preloadAlbumPhoto = (index: number) => {
  if (typeof Image === 'undefined') return
  const normalizedIndex = (index + facebookPhotos.length) % facebookPhotos.length
  const source = facebookPhotos[normalizedIndex]?.image
  if (!source || albumImagePreloads.has(source)) return

  const image = new Image()
  image.decoding = 'async'
  image.src = source
  albumImagePreloads.set(source, image)
}

const preloadAlbumNeighbours = (index: number) => {
  preloadAlbumPhoto(index)
  preloadAlbumPhoto(index - 1)
  preloadAlbumPhoto(index + 1)
}

const openPhoto = (index: number) => {
  preloadAlbumNeighbours(index)
  standalonePhoto.value = null
  selectedPhotoIndex.value = index
  nextTick(() => {
    if (!photoDialog.value?.open) photoDialog.value?.showModal()
  })
}

const openImage = (image: string, alt: string, meta = '') => {
  const albumIndex = facebookPhotos.findIndex(photo => photo.image === image)
  if (albumIndex >= 0) {
    openPhoto(albumIndex)
    return
  }

  selectedPhotoIndex.value = null
  standalonePhoto.value = { image, alt, meta }
  nextTick(() => {
    if (!photoDialog.value?.open) photoDialog.value?.showModal()
  })
}

const closePhoto = () => {
  if (photoDialog.value?.open) photoDialog.value.close()
  selectedPhotoIndex.value = null
  standalonePhoto.value = null
}

const stepPhoto = (direction: -1 | 1) => {
  if (selectedPhotoIndex.value === null) return
  const nextIndex = (
    selectedPhotoIndex.value + direction + facebookPhotos.length
  ) % facebookPhotos.length
  preloadAlbumNeighbours(nextIndex)
  selectedPhotoIndex.value = nextIndex
}

const openProduct = (index: number) => {
  selectedProductIndex.value = index
  nextTick(() => {
    const dialog = catalogDialog.value
    if (!dialog) return

    if (!dialog.open) dialog.showModal()

    // Both containers can become the scroll surface at different breakpoints.
    // Reset them after the dialog enters the top layer so every product opens
    // from its title/image instead of keeping the previous product's position.
    requestAnimationFrame(() => {
      dialog.scrollTop = 0
      dialog.querySelector<HTMLElement>('.catalog-detail')?.scrollTo({ top: 0, left: 0 })
      dialog.querySelector<HTMLElement>('.catalog-detail-body')?.scrollTo({ top: 0, left: 0 })
    })
  })
}

const closeProduct = () => {
  if (catalogDialog.value?.open) catalogDialog.value.close()
  selectedProductIndex.value = null
}

const scrollToTop = () => window.scrollTo({ top: 0, behavior: 'smooth' })

const showHomeSection = (id: string) => {
  const isAlreadyHome = currentView.value === 'home'
  currentView.value = 'home'
  menuOpen.value = false
  closeProduct()

  if (!isAlreadyHome) {
    pendingHomeSection.value = id
    return
  }

  nextTick(() => {
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
    setupRevealAnimations()
  })
}

const showCatalog = () => {
  const isAlreadyCatalog = currentView.value === 'catalog'
  currentView.value = 'catalog'
  menuOpen.value = false
  pendingHomeSection.value = null
  closeProduct()

  if (!isAlreadyCatalog) return

  nextTick(() => {
    window.scrollTo({ top: 0, behavior: 'auto' })
    setupRevealAnimations()
  })
}

const onViewEntered = () => {
  nextTick(() => {
    setupRevealAnimations()

    if (currentView.value === 'catalog') {
      window.scrollTo({ top: 0, behavior: 'auto' })
      return
    }

    const id = pendingHomeSection.value
    pendingHomeSection.value = null
    if (id) document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
  })
}

const onScroll = () => {
  scrolled.value = window.scrollY > 28
  const scrollable = Math.max(document.documentElement.scrollHeight - window.innerHeight, 1)
  scrollProgress.value = Math.min((window.scrollY / scrollable) * 100, 100)
}

const syncViewport = () => {
  viewportWidth.value = Math.round(window.visualViewport?.width ?? window.innerWidth)
  if (viewportWidth.value > 1080) menuOpen.value = false
}

const setupRevealAnimations = () => {
  revealObserver?.disconnect()
  const elements = [...document.querySelectorAll<HTMLElement>('[data-reveal]')]

  if (!('IntersectionObserver' in window)) {
    elements.forEach(element => element.classList.add('is-visible'))
    return
  }

  revealObserver = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (!entry.isIntersecting) return
      entry.target.classList.add('is-visible')
      revealObserver?.unobserve(entry.target)
    })
  }, { rootMargin: '0px 0px -8% 0px', threshold: 0.12 })

  elements.forEach((element, index) => {
    element.classList.remove('is-visible')
    element.style.setProperty('--reveal-delay', `${Math.min(index % 5, 4) * 70}ms`)
    revealObserver?.observe(element)
  })
}

onMounted(() => {
  document.documentElement.lang = 'zh-Hans'
  document.documentElement.classList.add('motion-ready')
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', syncViewport, { passive: true })
  window.addEventListener('orientationchange', syncViewport, { passive: true })
  window.visualViewport?.addEventListener('resize', syncViewport, { passive: true })
  syncViewport()
  onScroll()
  nextTick(setupRevealAnimations)
})

onBeforeUnmount(() => {
  document.documentElement.classList.remove('motion-ready')
  revealObserver?.disconnect()
  if (albumScrollFrame !== null) cancelAnimationFrame(albumScrollFrame)
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', syncViewport)
  window.removeEventListener('orientationchange', syncViewport)
  window.visualViewport?.removeEventListener('resize', syncViewport)
})

const seo = computed(() => {
  if (locale.value === 'en') {
    return {
      title: currentView.value === 'catalog'
        ? 'Dragon Incense Catalogue | Heng Yau Enterprise Malaysia'
        : 'Handmade Dragon Incense Malaysia | Heng Yau Enterprise',
      description: 'Heng Yau Enterprise is a Malaysian handmade dragon incense maker with 30+ years of experience in Kampung Chuah, offering custom 8–24 ft incense for temple festivals and deity birthdays.',
      imageAlt: 'Heng Yau Enterprise monumental dragon incense illuminated for a temple celebration',
    }
  }

  return {
    title: currentView.value === 'catalog'
      ? '马来西亚龙香与庙庆香品目录｜兴耀企业'
      : '马来西亚龙香厂家｜8尺至24尺手工大龙香与庙庆神诞订制｜兴耀企业',
    description: '兴耀企业（Heng Yau Enterprise）扎根马来西亚森美兰波德申朱湖区三十余年，专营手工龙香、大龙香与LED亮灯龙香（8尺至24尺），提供天公诞、九皇爷诞、庙庆神诞龙香、桃香、大二伯爷香、龙凤喷水香订制与小香批发。',
    imageAlt: '马来西亚兴耀企业庙庆手工彩绘亮灯高身龙香实景',
  }
})

const structuredData = computed(() => ({
  '@context': 'https://schema.org',
  '@graph': [
    {
      '@type': ['Organization', 'LocalBusiness'],
      '@id': `${siteUrl}/#organization`,
      name: '兴耀企业',
      alternateName: ['Heng Yau Enterprise', '兴耀龙香', '兴耀企业手工龙香'],
      url: siteUrl,
      logo: `${siteUrl}/images/heng-yau-logo-transparent-v6.webp`,
      image: `${siteUrl}/images/hero-led-night-v30.webp`,
      description: '扎根马来西亚森美兰州波德申朱湖区（Kampung Chuah）三十余年的传统手工龙香制作厂家，订制 8 尺至 24 尺大型龙香、LED亮灯龙香、桃香、大二伯爷香与龙凤喷水香，并供应小香、线香、盘香等常用寺庙用香批发。',
      slogan: '三十余年龙香手艺传承',
      telephone: '+60 16-363 3329',
      email: 'sainem38@gmail.com',
      address: {
        '@type': 'PostalAddress',
        '@id': `${siteUrl}/#postal-address`,
        streetAddress: 'Lot 455A, Stor (SKLC A21/5), Kampung Chuah',
        postalCode: '71960',
        addressLocality: 'Kampung Chuah, Port Dickson',
        addressRegion: 'Negeri Sembilan',
        addressCountry: 'MY',
      },
      hasMap: mapUrl,
      areaServed: [
        { '@type': 'Country', name: 'Malaysia' },
        { '@type': 'AdministrativeArea', name: 'Negeri Sembilan' },
        { '@type': 'AdministrativeArea', name: 'Selangor' },
        { '@type': 'AdministrativeArea', name: 'Kuala Lumpur' },
        { '@type': 'AdministrativeArea', name: 'Melaka' },
        { '@type': 'AdministrativeArea', name: 'Johor' },
        { '@type': 'AdministrativeArea', name: 'Perak' },
        { '@type': 'AdministrativeArea', name: 'Penang' },
      ],
      location: {
        '@type': 'Place',
        name: '兴耀企业朱湖区（Kampung Chuah）工坊',
        address: { '@id': `${siteUrl}/#postal-address` },
      },
      sameAs: [facebookUrl],
      contactPoint: {
        '@type': 'ContactPoint',
        telephone: '+60 16-363 3329',
        contactType: 'customer enquiries',
        availableLanguage: ['Chinese', 'English', 'Malay'],
      },
      knowsAbout: [
        '龙香', '龍香', '马来西亚龙香', '马来西亚龙香制造商', '手工龙香', '大型龙香', '大龙香', '24尺龙香', '21尺龙香', '定制龙香', '庙宇龙香', 'LED龙香', '龙香厂家', '龙香供应商', '龙香订制', '龙香批发', '拜天公龙香', '天公诞龙香', '九皇爷诞龙香', '庙庆龙香', '神诞龙香', '森美兰龙香制造厂', '波德申龙香', '朱湖区龙香', '雪隆龙香', '桃香', '大二伯爷香', '龙凤喷水香', '小香批发', '寺庙用香',
        'Dragon Joss Stick Manufacturer Malaysia', 'Giant Dragon Joss Stick', 'Handmade Dragon Incense', 'Custom Dragon Joss Stick', 'Traditional Joss Stick Manufacturer', 'Dragon Joss Stick Supplier', '24 Feet Dragon Joss Stick', '21 Feet Dragon Joss Stick', 'Dragon Joss Stick for Temple', 'Tian Gong Birthday Dragon Incense', 'Nine Emperor Gods Festival Dragon Incense',
        'Pengilang Dupa Naga Malaysia', 'Colok Naga Malaysia', 'Kilang Colok Naga Negeri Sembilan', 'Dupa Naga Besar',
      ],
      hasOfferCatalog: {
        '@type': 'OfferCatalog',
        name: '兴耀企业香品目录',
        itemListElement: copy.zh.products.items.map((item, index) => ({
          '@type': 'Offer',
          position: index + 1,
          itemOffered: {
            '@type': 'Service',
            name: item.name,
            alternateName: copy.en.products.items[index]?.name,
            serviceType: item.name,
            description: item.text,
            image: `${siteUrl}${item.image}`,
            provider: { '@id': `${siteUrl}/#organization` },
            areaServed: { '@type': 'Country', name: 'Malaysia' },
          },
        })),
      },
    },
    {
      '@type': 'WebSite',
      '@id': `${siteUrl}/#website`,
      url: siteUrl,
      name: '兴耀企业｜Heng Yau Enterprise',
      publisher: { '@id': `${siteUrl}/#organization` },
      inLanguage: ['zh-Hans', 'en'],
    },
    {
      '@type': 'WebPage',
      '@id': `${siteUrl}/#webpage`,
      url: siteUrl,
      name: seo.value.title,
      description: seo.value.description,
      isPartOf: { '@id': `${siteUrl}/#website` },
      about: { '@id': `${siteUrl}/#organization` },
      primaryImageOfPage: {
        '@type': 'ImageObject',
        url: `${siteUrl}/images/hero-led-night-v30.webp`,
      },
      inLanguage: locale.value === 'zh' ? 'zh-Hans' : 'en',
    },
    {
      '@type': 'FAQPage',
      '@id': `${siteUrl}/#dragon-incense-faq`,
      inLanguage: 'zh-Hans',
      mainEntity: [
        ...copy.zh.faq.items.map(item => ({
          '@type': 'Question',
          name: item.question,
          acceptedAnswer: {
            '@type': 'Answer',
            text: item.answer,
          },
        })),
      ],
    },
  ],
}))

useSeoMeta({
  title: () => seo.value.title,
  description: () => seo.value.description,
  robots: robotsDirective,
  ogType: 'website',
  ogSiteName: '兴耀企业 Heng Yau Enterprise',
  ogTitle: () => seo.value.title,
  ogDescription: () => seo.value.description,
  ogUrl: siteUrl,
  ogImage: `${siteUrl}/images/hero-led-night-v30.webp`,
  ogImageAlt: () => seo.value.imageAlt,
  ogLocale: () => locale.value === 'zh' ? 'zh_MY' : 'en_MY',
  twitterCard: 'summary_large_image',
  twitterTitle: () => seo.value.title,
  twitterDescription: () => seo.value.description,
  twitterImage: `${siteUrl}/images/hero-led-night-v30.webp`,
})

useHead(() => ({
  htmlAttrs: { lang: locale.value === 'zh' ? 'zh-Hans' : 'en' },
  link: [
    { rel: 'canonical', href: siteUrl },
    { rel: 'alternate', hreflang: 'zh-Hans-MY', href: `${siteUrl}/` },
    { rel: 'alternate', hreflang: 'en-MY', href: `${siteUrl}/dragon-joss-stick-manufacturer-malaysia/` },
    { rel: 'alternate', hreflang: 'ms-MY', href: `${siteUrl}/pengilang-dupa-naga-malaysia/` },
    { rel: 'alternate', hreflang: 'x-default', href: `${siteUrl}/` },
  ],
  meta: [
    { name: 'author', content: '兴耀企业 Heng Yau Enterprise' },
    { property: 'og:locale:alternate', content: locale.value === 'zh' ? 'en_MY' : 'zh_MY' },
  ],
  script: [
    {
      key: 'heng-yau-structured-data',
      type: 'application/ld+json',
      textContent: JSON.stringify(structuredData.value),
    },
  ],
}))
</script>

<template>
  <div
    class="site-shell"
    :class="{
      'is-english': locale === 'en',
      'menu-is-open': menuOpen,
      'is-mobile-viewport': isMobileViewport,
      'is-narrow-viewport': isNarrowViewport,
    }"
  >
    <header class="site-header" :class="{ 'is-scrolled': scrolled }">
      <div class="container header-inner">
        <button type="button" class="compact-brand" :aria-label="t.header.homeLabel" @click="showHomeSection('top')">
          <span class="header-logo-frame">
            <img src="/images/heng-yau-logo-transparent-v6.webp" alt="兴耀企业 Heng Yau Enterprise 马来西亚龙香标志">
          </span>
          <span class="compact-words">
            <strong>兴耀企业</strong>
            <small>{{ t.header.descriptor }}</small>
          </span>
        </button>

        <nav class="desktop-nav" :aria-label="t.nav.aria">
          <button type="button" @click="showHomeSection('dragon')">{{ t.nav.dragon }}</button>
          <button type="button" :class="{ 'is-active': currentView === 'catalog' }" @click="showCatalog">{{ t.nav.products }}</button>
          <button type="button" @click="showHomeSection('craft')">{{ t.nav.craft }}</button>
          <button type="button" @click="showHomeSection('story')">{{ t.nav.story }}</button>
          <button type="button" @click="showHomeSection('contact')">{{ t.nav.contact }}</button>
        </nav>

        <div class="header-actions">
          <button class="language-button" type="button" :aria-label="locale === 'zh' ? 'Switch to English' : '切换至中文'" @click="switchLanguage">
            <span :class="{ 'is-active': locale === 'zh' }">中</span>
            <i aria-hidden="true" />
            <span :class="{ 'is-active': locale === 'en' }">EN</span>
          </button>
          <a class="header-whatsapp" :href="whatsappUrl" target="_blank" rel="noopener" :aria-label="t.contact.aria">
            <WhatsAppIcon :size="20" />
          </a>
          <a class="header-facebook" :href="facebookUrl" target="_blank" rel="noopener" :aria-label="t.header.facebookLabel">
            <FacebookIcon :size="21" />
          </a>
          <button class="menu-button" type="button" :aria-label="t.header.menuLabel" :aria-expanded="menuOpen" @click="menuOpen = !menuOpen">
            <X v-if="menuOpen" :size="24" />
            <Menu v-else :size="24" />
          </button>
        </div>
      </div>

      <nav class="mobile-nav" :class="{ 'is-open': menuOpen }" :aria-label="t.nav.aria">
        <button type="button" @click="showHomeSection('dragon')">{{ t.nav.dragon }}</button>
        <button type="button" @click="showCatalog">{{ t.nav.products }}</button>
        <button type="button" @click="showHomeSection('craft')">{{ t.nav.craft }}</button>
        <button type="button" @click="showHomeSection('story')">{{ t.nav.story }}</button>
        <button type="button" @click="showHomeSection('contact')">{{ t.nav.contact }}</button>
        <a :href="facebookUrl" target="_blank" rel="noopener">
          <FacebookIcon :size="18" />
          {{ t.contact.facebookButton }}
          <ArrowUpRight :size="16" />
        </a>
      </nav>
      <div class="scroll-progress" aria-hidden="true"><span :style="{ width: `${scrollProgress}%` }" /></div>
    </header>

    <Transition name="page-switch" mode="out-in" @after-enter="onViewEntered">
      <main v-if="currentView === 'home'">
      <section
        id="top"
        class="hero"
        :style="{ '--pointer-x': `${heroPointer.x}%`, '--pointer-y': `${heroPointer.y}%` }"
        @pointermove="onHeroPointerMove"
      >
        <img class="hero-image" src="/images/hero-led-night-v30.webp" :alt="t.hero.imageAlt">
        <div class="hero-shade" />
        <div class="ember-glow" />
        <div class="hero-embers" aria-hidden="true">
          <span v-for="n in 10" :key="n" />
        </div>
        <div class="incense-smoke-plumes hero-smoke-plumes" aria-hidden="true">
          <span /><span /><span />
        </div>

        <div class="container hero-layout">
          <div class="hero-copy" data-reveal="hero">
            <a :href="whatsappUrl" target="_blank" rel="noopener" class="hero-countdown-pill">
              <span class="pulse-dot" aria-hidden="true" />
              <strong>
                {{ locale === 'zh'
                  ? `距 ${nextFestival.zh} 倒数 ${nextFestival.days} 天`
                  : `${nextFestival.days} days to ${nextFestival.en}` }}
              </strong>
              <small>{{ locale === 'zh' ? nextFestival.subZh : nextFestival.subEn }}</small>
            </a>
            <p class="hero-kicker">{{ t.hero.kicker }}</p>
            <h1>
              <span>{{ t.hero.title }}</span>
              <em>{{ t.hero.accent }}</em>
            </h1>
            <p class="hero-text">{{ t.hero.text }}</p>
            <div class="hero-actions">
              <button type="button" class="button button-primary" @click="showHomeSection('catalogue')">
                {{ t.hero.primary }}
                <ArrowDown :size="18" />
              </button>
              <a :href="whatsappUrl" class="button button-ghost" target="_blank" rel="noopener">
                <WhatsAppIcon :size="19" />
                {{ t.hero.secondary }}
              </a>
            </div>
            <div class="hero-note">
              <Flame :size="18" />
              <span>{{ t.hero.note }}</span>
            </div>
          </div>

          <p class="hero-product-note">{{ t.hero.productLabel }}<br><span>{{ t.hero.productEn }}</span></p>
        </div>

        <button type="button" class="scroll-cue" @click="showHomeSection('dragon')">
          <span>{{ t.hero.scroll }}</span>
          <ArrowDown :size="17" />
        </button>
      </section>

      <div class="brand-ribbon" aria-hidden="true">
        <div class="ribbon-track">
          <template v-for="repeat in 2" :key="repeat">
            <template v-for="item in t.ribbon" :key="`${repeat}-${item}`">
              <span>{{ item }}</span>
              <i>香</i>
            </template>
          </template>
        </div>
      </div>

      <section class="proof-strip" :aria-label="locale === 'zh' ? '兴耀企业制香资料' : 'Heng Yau incense-making facts'">
        <div class="container proof-grid">
          <div v-for="item in t.proof" :key="item.value" class="proof-item">
            <strong>{{ item.value }}</strong>
            <span>{{ item.label }}</span>
          </div>
        </div>
      </section>

      <section id="dragon" class="dragon-feature section-pad">
        <div class="container dragon-grid">
          <div class="dragon-copy" data-reveal="left">
            <p class="eyebrow">{{ t.dragon.label }}</p>
            <h2 class="preserve-lines">{{ t.dragon.title }}</h2>
            <p class="large-body">{{ t.dragon.body }}</p>
            <div class="feature-tags">
              <span v-for="tag in t.dragon.tags" :key="tag">{{ tag }}</span>
            </div>
          </div>

          <div class="dragon-collage" data-reveal="right">
            <figure class="collage-main">
              <button type="button" class="image-open-trigger" :aria-label="`${t.facebook.enlarge}: ${t.dragon.ceremonyAlt}`" @click="openImage('/images/fb-festival-field-v30.webp', t.dragon.ceremonyAlt, locale === 'zh' ? '森美兰 · 庙庆现场' : 'NEGERI SEMBILAN')">
                <img src="/images/fb-festival-field-v30.webp" :alt="t.dragon.ceremonyAlt">
                <span><Maximize2 :size="18" /></span>
              </button>
            </figure>
            <figure class="collage-detail">
              <button type="button" class="image-open-trigger" :aria-label="`${t.facebook.enlarge}: ${t.dragon.craftAlt}`" @click="openImage('/images/fb-temple-trio-day-v30.webp', t.dragon.craftAlt, 'PORT DICKSON')">
                <img src="/images/fb-temple-trio-day-v30.webp" :alt="t.dragon.craftAlt">
                <span><Maximize2 :size="18" /></span>
              </button>
            </figure>
            <div class="round-stamp">{{ t.dragon.stamp }}</div>
            <span class="collage-line line-one" />
            <span class="collage-line line-two" />
          </div>
        </div>
      </section>

      <section id="catalogue" class="catalogue-teaser section-pad">
        <div class="container catalogue-teaser-grid">
          <div class="catalogue-teaser-copy" data-reveal="left">
            <p class="eyebrow">{{ t.products.label }}</p>
            <h2 class="preserve-lines">{{ t.products.title }}</h2>
            <p>{{ t.products.intro }}</p>
            <button type="button" class="button button-primary" @click="showCatalog">
              <BookOpen :size="19" />
              {{ t.products.viewAll }}
              <ArrowUpRight :size="17" />
            </button>
          </div>
          <div class="catalogue-teaser-photos" data-reveal="right">
            <figure class="teaser-photo-large">
              <button type="button" class="image-open-trigger" :aria-label="`${t.facebook.enlarge}: ${t.dragon.ceremonyAlt}`" @click="openImage('/images/catalog-dragon-21ft-v26.webp', t.dragon.ceremonyAlt, locale === 'zh' ? '21 尺亮灯龙香' : '21 FT ILLUMINATED DRAGON INCENSE')">
                <img src="/images/catalog-dragon-21ft-v26.webp" :alt="t.dragon.ceremonyAlt" loading="lazy">
                <span><Maximize2 :size="18" /></span>
              </button>
            </figure>
          </div>
        </div>

        <div class="container catalogue-visual-wrap" data-reveal>
          <div class="filter-bar" role="tablist" :aria-label="locale === 'zh' ? '筛选香品规格' : 'Filter incense catalogue'">
            <button type="button" :class="{ 'is-active': productFilter === 'all' }" @click="productFilter = 'all'">
              {{ locale === 'zh' ? '全部香品 (12)' : 'All Offerings (12)' }}
            </button>
            <button type="button" :class="{ 'is-active': productFilter === 'standard' }" @click="productFilter = 'standard'">
              {{ locale === 'zh' ? '8–18 尺龙香' : '8–18 ft Standard' }}
            </button>
            <button type="button" :class="{ 'is-active': productFilter === 'giant' }" @click="productFilter = 'giant'">
              {{ locale === 'zh' ? '21–24 尺巨型主香' : '21–24 ft Giant' }}
            </button>
            <button type="button" :class="{ 'is-active': productFilter === 'special' }" @click="productFilter = 'special'">
              {{ locale === 'zh' ? '桃香 · 伯爷 · 喷水 · 批发' : 'Peach · Deity · Fountain' }}
            </button>
          </div>
          <TransitionGroup name="card-fade" tag="div" class="catalogue-visual-grid" :aria-label="t.products.pageTitle">
            <article
              v-for="item in filteredProducts"
              :key="item.name"
              class="catalogue-visual-card"
            >
              <button type="button" class="catalogue-visual-trigger" @click="openProduct(item.originalIndex)">
                <div class="catalogue-visual-media">
                  <img :src="getThumbPath(item.image)" :alt="item.alt" width="640" height="800" loading="lazy" decoding="async">
                  <span class="catalogue-visual-badge">
                    {{ item.no }}<small v-if="isNumericProductNo(item.no)">{{ locale === 'zh' ? '尺' : 'FT' }}</small>
                  </span>
                  <span class="catalogue-visual-zoom" aria-hidden="true"><ArrowUpRight :size="16" /></span>
                </div>
                <div class="catalogue-visual-meta">
                  <h3>{{ item.name }}</h3>
                  <small>{{ item.type }}</small>
                </div>
              </button>
            </article>
          </TransitionGroup>
        </div>
      </section>

      <section id="facebook" class="facebook-gallery-section section-pad">
        <div class="container">
          <div class="album-heading" data-reveal>
            <div>
              <p class="eyebrow eyebrow-light">{{ t.facebook.label }} · 12 REAL WORKS</p>
              <h2>{{ t.facebook.title }}</h2>
            </div>
            <div class="filter-bar filter-bar-dark" role="tablist" :aria-label="locale === 'zh' ? '筛选实拍相册' : 'Filter gallery photos'">
              <button type="button" :class="{ 'is-active': photoFilter === 'all' }" @click="photoFilter = 'all'">
                {{ locale === 'zh' ? '全部实拍 (12)' : 'All (12)' }}
              </button>
              <button type="button" :class="{ 'is-active': photoFilter === 'night' }" @click="photoFilter = 'night'">
                {{ locale === 'zh' ? '夜间亮灯' : 'Night LED' }}
              </button>
              <button type="button" :class="{ 'is-active': photoFilter === 'temple' }" @click="photoFilter = 'temple'">
                {{ locale === 'zh' ? '庙前大场面' : 'Temples' }}
              </button>
              <button type="button" :class="{ 'is-active': photoFilter === 'craft' }" @click="photoFilter = 'craft'">
                {{ locale === 'zh' ? '工坊与比例' : 'Workshop' }}
              </button>
            </div>
          </div>
          <TransitionGroup
            name="card-fade"
            tag="div"
            class="facebook-masonry-grid"
            :aria-label="t.facebook.label"
          >
            <figure
              v-for="photo in filteredPhotos"
              :key="photo.image"
              class="facebook-masonry-card"
            >
              <button
                type="button"
                class="album-photo-trigger"
                :aria-label="`${t.facebook.enlarge}: ${locale === 'zh' ? photo.zhTitle : photo.enTitle}`"
                @click="openPhoto(photo.originalIndex)"
                @pointerenter="preloadAlbumNeighbours(photo.originalIndex)"
              >
                <img :src="photo.thumb" :alt="locale === 'zh' ? photo.zhTitle : photo.enTitle" width="640" height="800" loading="lazy" decoding="async">
                <span class="album-caption">
                  <small>{{ locale === 'zh' ? photo.zhMeta : photo.enMeta }}</small>
                  <strong>{{ locale === 'zh' ? photo.zhTitle : photo.enTitle }}</strong>
                </span>
                <span class="album-zoom" aria-hidden="true"><Maximize2 :size="19" /></span>
              </button>
            </figure>
          </TransitionGroup>

          <div class="temple-proof-bar" data-reveal>
            <div class="temple-proof-copy">
              <small>{{ locale === 'zh' ? '全马真实庙宇安装实录' : 'VERIFIED MALAYSIAN TEMPLE INSTALLATIONS' }}</small>
              <p>{{ locale === 'zh' ? '森州朱湖龙头宫 · Kuala Lukut 关帝庙 · 三保公宝诞 · 张公圣君宝诞 · Pulau Carey Estate 庙宇' : 'Chuah Long Tou Gong · Kuala Lukut Guan Di Temple · San Bao Gong · Zhang Gong Sheng Jun · Pulau Carey Estate' }}</p>
            </div>
            <a href="/temple-projects/" class="button button-light">
              {{ locale === 'zh' ? '查看完整庙宇案例库' : 'View Temple Projects' }}
              <ArrowUpRight :size="17" />
            </a>
          </div>
        </div>
      </section>

      <section id="craft" class="craft-section">
        <img class="craft-backdrop" src="/images/fb-workshop-craft-row-v30.webp" :alt="t.craft.imageAlt" loading="lazy">
        <div class="craft-overlay" />
        <div class="container craft-layout">
          <div class="craft-copy" data-reveal>
            <p class="eyebrow eyebrow-light">{{ t.craft.label }}</p>
            <h2 class="preserve-lines">{{ t.craft.title }}</h2>
            <p>{{ t.craft.body }}</p>
          </div>
          <div class="craft-steps">
            <article v-for="step in t.craft.steps" :key="step.no" data-reveal="card">
              <span class="step-number">{{ step.no }}</span>
              <component :is="step.icon" :size="25" :stroke-width="1.5" />
              <div>
                <h3>{{ step.title }}</h3>
                <p>{{ step.text }}</p>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section id="story" class="story-section section-pad">
        <div class="container story-layout">
          <div class="logo-showcase" data-reveal="left">
            <span class="corner corner-tl" />
            <span class="corner corner-tr" />
            <span class="corner corner-bl" />
            <span class="corner corner-br" />
            <img src="/images/heng-yau-logo-transparent-v6.webp" :alt="t.story.markAlt" loading="lazy">
          </div>

          <div class="story-copy" data-reveal="right">
            <p class="eyebrow">{{ t.story.label }}</p>
            <h2 class="preserve-lines">{{ t.story.title }}</h2>
            <p>{{ t.story.body }}</p>
            <blockquote>{{ t.story.quote }}</blockquote>
            <div class="identity-line">
              <span>兴耀</span>
              <i />
              <span>兴耀企业</span>
            </div>
          </div>
        </div>
      </section>

      <section class="ceremony-banner">
        <img src="/images/fb-night-led-row-v30.webp" :alt="t.ceremony.imageAlt" loading="lazy">
        <div class="ceremony-shade" />
        <div class="incense-smoke-plumes ceremony-smoke-plumes" aria-hidden="true">
          <span /><span /><span />
        </div>
        <div class="container ceremony-type" data-reveal>
          <p class="eyebrow eyebrow-light">{{ t.ceremony.label }}</p>
          <h2 class="preserve-lines">{{ t.ceremony.title }}</h2>
          <a :href="whatsappUrl" class="button button-light" target="_blank" rel="noopener">
            <WhatsAppIcon :size="19" />
            {{ t.ceremony.action }}
          </a>
        </div>
      </section>

      <section class="guides-section guides-compact section-pad">
        <div class="container">
          <div class="guides-compact-head" data-reveal>
            <div>
              <p class="eyebrow eyebrow-light">{{ t.guides.label }}</p>
              <h2 class="preserve-lines">{{ t.guides.title }}</h2>
            </div>
          </div>
          <div class="guides-compact-grid">
            <a
              v-for="(guide, index) in t.guides.items"
              :key="guide.url"
              class="guide-pill"
              :href="guide.url"
              data-reveal="card"
            >
              <span class="guide-pill-index">0{{ index + 1 }}</span>
              <div class="guide-pill-body">
                <small>{{ guide.meta }}</small>
                <h3>{{ guide.title }}</h3>
              </div>
              <span class="guide-pill-arrow" aria-hidden="true"><ArrowUpRight :size="18" /></span>
            </a>
          </div>
        </div>
      </section>

      <section class="faq-section section-pad">
        <div class="container faq-layout">
          <div class="faq-heading" data-reveal="left">
            <p class="eyebrow">{{ t.faq.label }}</p>
            <h2 class="preserve-lines">{{ t.faq.title }}</h2>
            <p>{{ t.faq.intro }}</p>
          </div>
          <div class="faq-list" data-reveal="right">
            <details v-for="(item, index) in t.faq.items" :key="item.question" :open="index === 0">
              <summary>
                <span>{{ item.question }}</span>
                <i aria-hidden="true" />
              </summary>
              <p>{{ item.answer }}</p>
            </details>
          </div>
        </div>
      </section>

      <section id="contact" class="contact-section section-pad">
        <div class="container contact-layout" data-reveal>
          <div class="contact-heading">
            <p class="eyebrow eyebrow-light">{{ t.contact.label }}</p>
            <h2 class="preserve-lines">{{ t.contact.title }}</h2>
            <p>{{ t.contact.body }}</p>
          </div>
          <div class="contact-action">
            <a :href="whatsappUrl" class="whatsapp-button" target="_blank" rel="noopener">
              <span class="contact-channel-icon"><WhatsAppIcon :size="25" /></span>
              <span class="contact-channel-copy">
                <strong>{{ t.contact.button }}</strong>
                <small>{{ t.contact.whatsappMeta }}</small>
              </span>
              <ArrowUpRight :size="20" />
            </a>

            <div class="contact-details">
              <a :href="mapUrl" target="_blank" rel="noopener">
                <MapPin :size="21" />
                <span>
                  <small>{{ t.contact.addressLabel }}</small>
                  <strong>{{ t.contact.address }}</strong>
                  <em>{{ t.contact.mapAction }} ↗</em>
                </span>
              </a>
              <a :href="emailUrl">
                <Mail :size="21" />
                <span>
                  <small>{{ t.contact.emailLabel }}</small>
                  <strong>{{ t.contact.email }}</strong>
                </span>
              </a>
              <a :href="facebookUrl" target="_blank" rel="noopener" :aria-label="t.contact.facebookAria">
                <FacebookIcon :size="21" />
                <span>
                  <small>{{ t.contact.facebookButton }}</small>
                  <strong>{{ t.contact.facebookMeta }}</strong>
                </span>
              </a>
            </div>
          </div>
        </div>
      </section>
      </main>

      <main v-else class="catalog-page">
      <section class="catalog-page-hero">
        <img src="/images/fb-temple-trio-day-v30.webp" :alt="t.dragon.ceremonyAlt">
        <div class="catalog-page-shade" />
        <div class="container catalog-page-heading" data-reveal>
          <button type="button" class="catalog-page-back" @click="showHomeSection('top')">
            <ArrowLeft :size="18" />
            {{ t.products.backHome }}
          </button>
          <p class="eyebrow eyebrow-light">{{ t.products.pageEyebrow }}</p>
          <h1>{{ t.products.pageTitle }}</h1>
          <p>{{ t.products.pageIntro }}</p>
        </div>
      </section>

      <section class="products-section catalog-page-products section-pad">
        <div class="container">
          <div class="catalog-page-lead" data-reveal>
            <p>{{ t.products.intro }}</p>
          </div>

          <div class="product-gallery">
            <article
              v-for="(item, index) in t.products.items"
              :key="item.name"
              class="product-card"
              data-reveal="card"
            >
              <button class="catalog-card-trigger" type="button" @click="openProduct(index)">
                <div class="product-image-wrap">
                  <img class="product-image-backdrop" :src="item.image" alt="" aria-hidden="true">
                  <img class="product-image-main" :src="item.image" :alt="item.alt" loading="lazy">
                  <span class="product-number" :class="{ 'is-label': !isNumericProductNo(item.no) }">
                    {{ item.no }}<small v-if="isNumericProductNo(item.no)">{{ locale === 'zh' ? '尺' : 'FT' }}</small>
                  </span>
                </div>
                <div class="product-info">
                  <div>
                    <p class="product-type">{{ item.type }}</p>
                    <h3>{{ item.name }}</h3>
                    <small>{{ item.en }}</small>
                  </div>
                  <p>{{ item.text }}</p>
                  <span class="catalog-card-action">
                    <BookOpen :size="18" />
                    {{ t.products.explore }}
                    <ArrowUpRight :size="17" />
                  </span>
                </div>
              </button>
            </article>
          </div>
        </div>
      </section>
      </main>
    </Transition>

    <dialog
      ref="catalogDialog"
      class="catalog-dialog"
      :aria-label="selectedProduct?.name"
      @click.self="closeProduct"
      @close="selectedProductIndex = null"
    >
      <article v-if="selectedProduct" class="catalog-detail">
        <button
          type="button"
          class="catalog-dialog-close"
          :aria-label="t.products.dialogClose"
          @click="closeProduct"
        >
          <X :size="22" />
        </button>

        <div class="catalog-detail-hero">
          <img class="product-image-backdrop" :src="selectedProduct.image" alt="" aria-hidden="true">
          <button type="button" class="catalog-hero-photo" :aria-label="`${t.facebook.enlarge}: ${selectedProduct.alt}`" @click="openImage(selectedProduct.image, selectedProduct.alt, selectedProduct.type)">
            <img class="product-image-main" :src="selectedProduct.image" :alt="selectedProduct.alt">
            <span><Maximize2 :size="19" /> {{ t.products.galleryLabel }}</span>
          </button>
          <div class="catalog-detail-shade" />
          <div class="catalog-detail-title">
            <p>{{ selectedProduct.type }}</p>
            <h2>{{ selectedProduct.name }}</h2>
            <span>{{ selectedProduct.en }}</span>
          </div>
        </div>

        <div class="catalog-detail-body">
          <p class="catalog-lede">{{ selectedProduct.summary }}</p>

          <div class="catalog-detail-grid">
            <section>
              <span class="catalog-detail-icon"><Clock3 :size="21" /></span>
              <p class="catalog-detail-label">{{ t.products.historyLabel }}</p>
              <p>{{ selectedProduct.history }}</p>
            </section>
            <section>
              <span class="catalog-detail-icon"><HeartHandshake :size="21" /></span>
              <p class="catalog-detail-label">{{ t.products.usesLabel }}</p>
              <ul>
                <li v-for="use in selectedProduct.uses" :key="use">{{ use }}</li>
              </ul>
            </section>
            <section>
              <span class="catalog-detail-icon"><Ruler :size="21" /></span>
              <p class="catalog-detail-label">{{ t.products.chooseLabel }}</p>
              <p>{{ selectedProduct.choose }}</p>
            </section>
          </div>

          <aside class="catalog-contact">
            <div>
              <strong>{{ t.products.contactLabel }}</strong>
              <p>{{ t.products.contactText }}</p>
            </div>
            <a :href="whatsappUrl" target="_blank" rel="noopener">
              <WhatsAppIcon :size="22" />
              {{ t.products.enquire }}
            </a>
          </aside>
        </div>
      </article>
    </dialog>

    <dialog
      ref="photoDialog"
      class="photo-dialog"
      :aria-label="selectedPhotoAlt"
      @click.self="closePhoto"
      @close="selectedPhotoIndex = null"
      @keydown.left.prevent="stepPhoto(-1)"
      @keydown.right.prevent="stepPhoto(1)"
    >
      <article v-if="selectedPhoto" class="photo-lightbox">
        <button type="button" class="photo-dialog-close" :aria-label="t.facebook.close" @click="closePhoto">
          <X :size="23" />
        </button>
        <button v-if="selectedPhotoIndex !== null" type="button" class="photo-step photo-step-previous" :aria-label="t.facebook.previous" @click="stepPhoto(-1)">
          <ChevronLeft :size="29" />
        </button>
        <figure>
          <img :src="selectedPhoto.image" :alt="selectedPhotoAlt">
          <figcaption>
            <div>
              <small v-if="selectedPhotoMeta">{{ selectedPhotoMeta }}</small>
              <p>{{ selectedPhotoAlt }}</p>
            </div>
            <span v-if="selectedPhotoPosition">{{ selectedPhotoPosition }}</span>
          </figcaption>
        </figure>
        <button v-if="selectedPhotoIndex !== null" type="button" class="photo-step photo-step-next" :aria-label="t.facebook.next" @click="stepPhoto(1)">
          <ChevronRight :size="29" />
        </button>
      </article>
    </dialog>

    <footer class="site-footer">
      <div class="container footer-main">
        <div class="footer-brand">
          <span class="footer-logo-frame">
            <img src="/images/heng-yau-logo-transparent-v6.webp" alt="兴耀企业 Heng Yau Enterprise 马来西亚龙香标志">
          </span>
          <div>
            <strong>兴耀企业</strong>
            <p>{{ t.footer.descriptor }}</p>
          </div>
        </div>
        <div class="footer-wordmark">
          <strong>兴耀企业</strong>
          <small>HENG YAU ENTERPRISE</small>
        </div>
      </div>
      <div class="container footer-bottom">
        <p>© {{ new Date().getFullYear() }} {{ t.footer.rights }}</p>
        <button type="button" @click="scrollToTop">
          {{ t.footer.top }}
          <ArrowDown :size="15" />
        </button>
      </div>
    </footer>

  </div>
</template>
