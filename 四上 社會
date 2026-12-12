import React, { useState, useEffect, useRef } from 'react';
import {
  Users, Settings, Trash2, ArrowLeft, CheckCircle, Compass, Map, Key,
  Coins, Gift, ArrowRight, XCircle, Edit3, Lock, AlertTriangle,
  Anchor, Type, Check, Volume2, VolumeX, QrCode, Image as ImageIcon,
  Pencil, X, Cloud, CloudOff, RefreshCw, RotateCcw
} from 'lucide-react';

// ==========================================
// 0. Supabase 雲端連線設定 (讀取 Vercel 環境變數)
// ==========================================
const SUPABASE_URL = import.meta.env.VITE_SUPABASE_URL || '';
const SUPABASE_KEY = import.meta.env.VITE_SUPABASE_ANON_KEY || '';
const HAS_SUPABASE = Boolean(SUPABASE_URL && SUPABASE_KEY);

async function fetchCloudConfig() {
  if (!HAS_SUPABASE) return null;
  try {
    const res = await fetch(`${SUPABASE_URL}/rest/v1/game_config?id=eq.main&select=data`, {
      headers: {
        apikey: SUPABASE_KEY,
        Authorization: `Bearer ${SUPABASE_KEY}`
      }
    });
    if (!res.ok) return null;
    const rows = await res.json();
    return rows?.[0]?.data || null;
  } catch (err) {
    console.error('Supabase 讀取失敗:', err);
    return null;
  }
}

async function saveCloudConfig(payload) {
  if (!HAS_SUPABASE) return false;
  try {
    const res = await fetch(`${SUPABASE_URL}/rest/v1/game_config`, {
      method: 'POST',
      headers: {
        apikey: SUPABASE_KEY,
        Authorization: `Bearer ${SUPABASE_KEY}`,
        'Content-Type': 'application/json',
        Prefer: 'resolution=merge-duplicates'
      },
      body: JSON.stringify({
        id: 'main',
        data: payload,
        updated_at: new Date().toISOString()
      })
    });
    return res.ok;
  } catch (err) {
    console.error('Supabase 寫入失敗:', err);
    return false;
  }
}

// ==========================================
// 1. 預設資料 (學生大頭貼與獎勵、6大關卡、盲盒、情境)
// ==========================================
const DEFAULT_AVATAR = "https://images.unsplash.com/photo-1518709268805-4e9042af9f23?q=80&w=300&auto=format&fit=crop";

const INITIAL_STUDENT_REWARDS = [
  {
    id: "01",
    avatar: "https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?q=80&w=300&auto=format&fit=crop",
    text: "沛均在幾何小勇士那一關表現得很棒喔！觀察力非常敏銳，不愧是海盜船上的航海士！",
    image: "https://images.unsplash.com/photo-1589998059171-987d88716cc9?q=80&w=800&auto=format&fit=crop"
  },
  {
    id: "02",
    avatar: "https://images.unsplash.com/photo-1543466835-00a7907e9de1?q=80&w=300&auto=format&fit=crop",
    text: "宸羽今天的拼寫非常正確，是個細心的小探險家，成功解開了寶藏密碼！",
    image: "https://images.unsplash.com/photo-1563241527-20044cb8fad0?q=80&w=800&auto=format&fit=crop"
  }
];

const INITIAL_STATIONS = [
  {
    id: 1, title: "第1關：琅琅上口", tag: "國語文表達",
    image: "https://images.unsplash.com/photo-1512820790803-83ca734da794?q=80&w=800&auto=format&fit=crop",
    description: "海盜船長要求大家朗讀航海日誌！請問在朗讀時，怎樣的表現最棒？",
    type: "multiple-choice",
    options: ["聲音響亮且帶有豐富情感", "越快唸完越厲害", "小小聲讓大家聽不見", "一邊跳舞一邊轉圈"],
    answer: 0,
    coinReward: 20,
    successMessage: "聲音宏亮！你絕對是個出色的航海發言人！",
    successImage: "https://images.unsplash.com/photo-1580582932707-520aed937b7b?q=80&w=800&auto=format&fit=crop"
  },
  {
    id: 2, title: "第2關：拼寫高手", tag: "ㄅㄆㄇ魔法",
    image: "https://images.unsplash.com/photo-1550592704-6c76defa99ce?q=80&w=800&auto=format&fit=crop",
    description: "請將左邊的動物與右邊正確的叫聲連起來，解開藏寶箱密碼！",
    type: "matching",
    pairs: [
      { left: "小貓咪", right: "喵喵叫" },
      { left: "小狗狗", right: "汪汪叫" },
      { left: "小鴨子", right: "呱呱叫" }
    ],
    coinReward: 25,
    successMessage: "連連看全部配對成功！寶箱順利打開了！",
    successImage: "https://images.unsplash.com/photo-1599050751795-6cdaafbc2319?q=80&w=800&auto=format&fit=crop"
  },
  {
    id: 3, title: "第3關：幾何小勇士", tag: "形狀與空間",
    image: "https://images.unsplash.com/photo-1618842676088-c4d48a6a7c9d?q=80&w=800&auto=format&fit=crop",
    description: "在神秘島嶼上發現一塊石板，有「四條一樣長的邊」和「四個直角」，請問它是什麼形狀？",
    type: "fill-in",
    answer: "正方形",
    coinReward: 30,
    successMessage: "形狀辨識完美！這就是傳說中的正方石板！",
    successImage: "https://images.unsplash.com/photo-1579546929518-9e396f3cc809?q=80&w=800&auto=format&fit=crop"
  },
  {
    id: 4, title: "第4關：數學天才", tag: "生活數學算術",
    image: "https://images.unsplash.com/photo-1611125832047-1d7b420063fa?q=80&w=800&auto=format&fit=crop",
    description: "請把下面的數字「由小到大」依序排列出來，啟動黃金機關！",
    type: "ordering",
    items: ["5", "12", "18", "25"],
    coinReward: 25,
    successMessage: "順序完全正確！你擁有成為黃金算術大師的潛力！",
    successImage: "https://images.unsplash.com/photo-1596701053887-fdf051a37c04?q=80&w=800&auto=format&fit=crop"
  },
  {
    id: 5, title: "第5關：安全小尖兵", tag: "校園安全",
    image: "https://images.unsplash.com/photo-1580582932707-520aed937b7b?q=80&w=800&auto=format&fit=crop",
    description: "在海盜船的走廊上活動時，哪種行為才是真正的安全小尖兵？",
    type: "multiple-choice",
    options: ["在走廊快速奔跑追逐", "走廊不奔跑、靠右慢行輕聲走", "滑著滑板穿過甲板", "爬到欄杆上探險"],
    answer: 1,
    coinReward: 20,
    successMessage: "沒錯！安全第一，才能繼續偉大的航道！",
    successImage: "https://images.unsplash.com/photo-1509062522246-3755977927d7?q=80&w=800&auto=format&fit=crop"
  },
  {
    id: 6, title: "第6關：清潔達人", tag: "環境與自理",
    image: "https://images.unsplash.com/photo-1528323273322-d81458248d40?q=80&w=800&auto=format&fit=crop",
    description: "尋寶活動結束後，發現自己的座位底下有紙屑和小垃圾，應該怎麼做？",
    type: "multiple-choice",
    options: ["踢到隔壁同學桌底", "裝作沒看見直接離開", "主動撿起並丟入垃圾桶", "留在原地等老師來清"],
    answer: 2,
    coinReward: 20,
    successMessage: "愛護環境最棒了！乾淨的船艙讓人心曠神怡！",
    successImage: "https://images.unsplash.com/photo-1512820790803-83ca734da794?q=80&w=800&auto=format&fit=crop"
  }
];

const INITIAL_GACHA = [
  { id: 1, name: "傳說中的幸運珍珠", emoji: "🦪" },
  { id: 2, name: "海盜船長的羅盤", emoji: "🧭" },
  { id: 3, name: "幽靈海域的神秘金鑰", emoji: "🗝️" },
  { id: 4, name: "深海守護寶石", emoji: "💎" },
  { id: 5, name: "海妖的七彩羽毛", emoji: "🪶" }
];

const INITIAL_INTRO = {
  title: "傳說中的黃金寶藏",
  image: "https://images.unsplash.com/photo-1596701053887-fdf051a37c04?q=80&w=800&auto=format&fit=crop",
  content: "歡迎來到充滿未知挑戰的神祕海域！\n據說，這片群島隱藏著梧南國小最珍貴的「多元評量大寶藏」。要獲得寶藏，你必須親自航向各個島嶼，運用你在學校學到的知識，解開所有的謎題！\n每解開一道謎題，就能獲得金幣，集滿金幣還能開啟神秘盲盒喔！"
};

// ==========================================
// 2. 內建解謎尋寶氣氛音樂 (Web Audio API，免外部音檔不斷線)
// ==========================================
class TreasureBgmEngine {
  constructor() {
    this.ctx = null;
    this.timer = null;
    this.step = 0;
    this.isPlaying = false;
  }

  playNote(freq, duration, volume = 0.08, type = 'triangle') {
    if (!this.ctx) return;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, this.ctx.currentTime);

    gain.gain.setValueAtTime(0.001, this.ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(volume, this.ctx.currentTime + 0.03);
    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);

    osc.connect(gain);
    gain.connect(this.ctx.destination);
    osc.start();
    osc.stop(this.ctx.currentTime + duration + 0.02);
  }

  start() {
    if (this.isPlaying) return;
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;
    if (!this.ctx) this.ctx = new AudioCtx();
    if (this.ctx.state === 'suspended') this.ctx.resume();

    // 神祕海盜尋寶旋律 (D Dorian 調式，輕快帶點懸疑感)
    const melody = [
      293.66, 0, 349.23, 392.00, 440.00, 0, 392.00, 349.23,
      329.63, 0, 293.66, 261.63, 293.66, 0, 220.00, 0,
      293.66, 349.23, 440.00, 523.25, 493.88, 0, 440.00, 392.00,
      349.23, 329.63, 293.66, 0, 293.66, 0, 0, 0
    ];
    const bass = [
      146.83, 0, 0, 0, 146.83, 0, 0, 0,
      130.81, 0, 0, 0, 146.83, 0, 110.00, 0,
      146.83, 0, 0, 0, 196.00, 0, 0, 0,
      174.61, 0, 164.81, 0, 146.83, 0, 0, 0
    ];

    this.isPlaying = true;
    this.timer = setInterval(() => {
      const idx = this.step % melody.length;
      if (melody[idx] > 0) this.playNote(melody[idx], 0.35, 0.07, 'triangle');
      if (bass[idx] > 0) this.playNote(bass[idx], 0.55, 0.05, 'sine');
      this.step++;
    }, 340);
  }

  stop() {
    this.isPlaying = false;
    if (this.timer) {
      clearInterval(this.timer);
      this.timer = null;
    }
  }
}

const bgmEngine = new TreasureBgmEngine();

// 音效播放系統 (使用 Web Audio API 確保快速不延遲)
const playSound = (type) => {
  try {
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;
    const ctx = new AudioCtx();
    const playTone = (freq, start, dur, wave = 'sine', vol = 0.15) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = wave;
      osc.frequency.setValueAtTime(freq, ctx.currentTime + start);
      gain.gain.setValueAtTime(vol, ctx.currentTime + start);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + start + dur);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(ctx.currentTime + start);
      osc.stop(ctx.currentTime + start + dur);
    };

    if (type === 'start') {
      playTone(523.25, 0, 0.15);
      playTone(659.25, 0.12, 0.15);
      playTone(783.99, 0.24, 0.3);
    } else if (type === 'correct') {
      playTone(587.33, 0, 0.12, 'triangle', 0.2);
      playTone(880.00, 0.12, 0.35, 'triangle', 0.2);
    } else if (type === 'wrong') {
      playTone(220, 0, 0.18, 'sawtooth', 0.12);
      playTone(170, 0.18, 0.3, 'sawtooth', 0.12);
    }
  } catch (e) {}
};

// 陣列隨機打亂工具
function shuffleArray(arr) {
  const copy = [...arr];
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [copy[i], copy[j]] = [copy[j], copy[i]];
  }
  return copy;
}

const PAIR_COLORS = [
  'bg-amber-500/25 border-amber-400 text-amber-200',
  'bg-cyan-500/25 border-cyan-400 text-cyan-200',
  'bg-emerald-500/25 border-emerald-400 text-emerald-200',
  'bg-pink-500/25 border-pink-400 text-pink-200'
];

export default function App() {
  const [view, setView] = useState('home');
  const [cloudStatus, setCloudStatus] = useState(HAS_SUPABASE ? 'syncing' : 'local'); // syncing, synced, error, local

  // 系統核心資料
  const [themeSettings, setThemeSettings] = useState(() => JSON.parse(localStorage.getItem('wunan_115_v10_theme')) || { main: '梧南國小 115學年度', sub: '一年級多元闖關評量' });
  const [introSettings, setIntroSettings] = useState(() => JSON.parse(localStorage.getItem('wunan_115_v10_intro')) || INITIAL_INTRO);
  const [questions, setQuestions] = useState(() => JSON.parse(localStorage.getItem('wunan_115_v10_questions')) || INITIAL_STATIONS);
  const [gachaList, setGachaList] = useState(() => JSON.parse(localStorage.getItem('wunan_115_v10_gacha')) || INITIAL_GACHA);
  const [wrongPenalty, setWrongPenalty] = useState(() => Number(localStorage.getItem('wunan_115_v10_penalty')) || 5);
  const [studentRewards, setStudentRewards] = useState(() => {
    const saved = JSON.parse(localStorage.getItem('wunan_115_v10_rewards'));
    return saved && saved.length > 0 ? saved : INITIAL_STUDENT_REWARDS;
  });

  // 學生闖關狀態
  const [studentInfo, setStudentInfo] = useState({ id: '', name: '' });
  const [score, setScore] = useState(0);
  const [completedStations, setCompletedStations] = useState([]);
  const [activeStationId, setActiveStationId] = useState(null);
  const [fillInText, setFillInText] = useState('');
  const [finalGacha, setFinalGacha] = useState(null);
  const [studentFeedback, setStudentFeedback] = useState(null);

  // 排列組合題型互動狀態
  const [orderPool, setOrderPool] = useState([]);
  const [orderSelected, setOrderSelected] = useState([]);

  // 連連看題型互動狀態
  const [matchLeftItems, setMatchLeftItems] = useState([]);
  const [matchRightItems, setMatchRightItems] = useState([]);
  const [selectedLeftIdx, setSelectedLeftIdx] = useState(null);
  const [matchedPairs, setMatchedPairs] = useState({}); // { leftIdx: rightIdx }

  // 教師後台表單狀態
  const [adminPasswordInput, setAdminPasswordInput] = useState('');
  const [editMainTitle, setEditMainTitle] = useState(themeSettings.main);
  const [editSubTitle, setEditSubTitle] = useState(themeSettings.sub);
  const [editIntroTitle, setEditIntroTitle] = useState(introSettings.title);
  const [editIntroImage, setEditIntroImage] = useState(introSettings.image);
  const [editIntroContent, setEditIntroContent] = useState(introSettings.content);

  // 關卡表單狀態
  const [editingQuestionId, setEditingQuestionId] = useState(null);
  const [qType, setQType] = useState('multiple-choice');
  const [newTitle, setNewTitle] = useState('');
  const [newTag, setNewTag] = useState('');
  const [newImage, setNewImage] = useState('');
  const [newDesc, setNewDesc] = useState('');
  const [newOptions, setNewOptions] = useState(['', '', '', '']);
  const [newMCQAnswer, setNewMCQAnswer] = useState(0);
  const [newFillAnswer, setNewFillAnswer] = useState('');
  const [newOrderText, setNewOrderText] = useState(''); // 每行一個項目（正確順序）
  const [newMatchPairs, setNewMatchPairs] = useState([
    { left: '', right: '' }, { left: '', right: '' }, { left: '', right: '' }, { left: '', right: '' }
  ]);
  const [newCoin, setNewCoin] = useState(20);
  const [newSuccMsg, setNewSuccMsg] = useState('');
  const [newSuccImg, setNewSuccImg] = useState('');

  // 盲盒與學生獎勵表單狀態
  const [newGachaName, setNewGachaName] = useState('');
  const [newGachaEmoji, setNewGachaEmoji] = useState('🎁');
  const [editingRewardId, setEditingRewardId] = useState(null);
  const [newRewardId, setNewRewardId] = useState('');
  const [newRewardAvatar, setNewRewardAvatar] = useState('');
  const [newRewardText, setNewRewardText] = useState('');
  const [newRewardImage, setNewRewardImage] = useState('');

  const questionFormRef = useRef(null);
  const rewardFormRef = useRef(null);

  // 背景音樂開關
  const [isBgmPlaying, setIsBgmPlaying] = useState(false);
  const toggleBgm = () => {
    if (isBgmPlaying) {
      bgmEngine.stop();
      setIsBgmPlaying(false);
    } else {
      bgmEngine.start();
      setIsBgmPlaying(true);
    }
  };

  useEffect(() => {
    return () => bgmEngine.stop();
  }, []);

  // 啟動時從 Supabase 載入最新資料
  const loadFromCloud = async () => {
    if (!HAS_SUPABASE) return;
    setCloudStatus('syncing');
    const data = await fetchCloudConfig();
    if (data) {
      if (data.themeSettings) {
        setThemeSettings(data.themeSettings);
        setEditMainTitle(data.themeSettings.main);
        setEditSubTitle(data.themeSettings.sub);
      }
      if (data.introSettings) {
        setIntroSettings(data.introSettings);
        setEditIntroTitle(data.introSettings.title);
        setEditIntroImage(data.introSettings.image);
        setEditIntroContent(data.introSettings.content);
      }
      if (data.questions) setQuestions(data.questions);
      if (data.gachaList) setGachaList(data.gachaList);
      if (typeof data.wrongPenalty === 'number') setWrongPenalty(data.wrongPenalty);
      if (data.studentRewards) setStudentRewards(data.studentRewards);
      setCloudStatus('synced');
    } else {
      setCloudStatus('synced'); // 雲端尚無資料，待老師第一次儲存後寫入
    }
  };

  useEffect(() => {
    loadFromCloud();
  }, []);

  // 本機備份
  useEffect(() => localStorage.setItem('wunan_115_v10_theme', JSON.stringify(themeSettings)), [themeSettings]);
  useEffect(() => localStorage.setItem('wunan_115_v10_intro', JSON.stringify(introSettings)), [introSettings]);
  useEffect(() => localStorage.setItem('wunan_115_v10_questions', JSON.stringify(questions)), [questions]);
  useEffect(() => localStorage.setItem('wunan_115_v10_gacha', JSON.stringify(gachaList)), [gachaList]);
  useEffect(() => localStorage.setItem('wunan_115_v10_penalty', wrongPenalty.toString()), [wrongPenalty]);
  useEffect(() => localStorage.setItem('wunan_115_v10_rewards', JSON.stringify(studentRewards)), [studentRewards]);

  // 統一寫入雲端函式
  const syncAllToCloud = async (overrides = {}) => {
    if (!HAS_SUPABASE) return;
    setCloudStatus('syncing');
    const payload = {
      themeSettings: overrides.themeSettings ?? themeSettings,
      introSettings: overrides.introSettings ?? introSettings,
      questions: overrides.questions ?? questions,
      gachaList: overrides.gachaList ?? gachaList,
      wrongPenalty: overrides.wrongPenalty ?? wrongPenalty,
      studentRewards: overrides.studentRewards ?? studentRewards
    };
    const ok = await saveCloudConfig(payload);
    setCloudStatus(ok ? 'synced' : 'error');
  };

  // 取得目前學生的大頭貼與資料
  const currentStudentProfile = studentRewards.find(r => r.id === studentInfo.id);
  const currentStudentAvatar = currentStudentProfile?.avatar || DEFAULT_AVATAR;

  // ==========================================
  // 遊戲流程邏輯
  // ==========================================
  const handleStartGame = () => {
    playSound('start');
    setView('login');
  };

  const handleLogin = (e) => {
    e.preventDefault();
    if (!studentInfo.id.trim() || !studentInfo.name.trim()) return alert("請輸入座號與姓名！");
    setStudentInfo({ id: studentInfo.id.trim(), name: studentInfo.name.trim() });
    setCompletedStations([]);
    setScore(0);
    setView('student_intro');
    if (!isBgmPlaying) {
      bgmEngine.start();
      setIsBgmPlaying(true);
    }
  };

  const initStationInteraction = (q) => {
    setFillInText('');
    if (q.type === 'ordering') {
      const items = (q.items || []).map((text, idx) => ({ id: `${idx}-${text}`, text }));
      setOrderPool(shuffleArray(items));
      setOrderSelected([]);
    } else if (q.type === 'matching') {
      const pairs = q.pairs || [];
      setMatchLeftItems(pairs.map((p, i) => ({ idx: i, text: p.left })));
      setMatchRightItems(shuffleArray(pairs.map((p, i) => ({ idx: i, text: p.right }))));
      setSelectedLeftIdx(null);
      setMatchedPairs({});
    }
  };

  const handleSelectStation = (id) => {
    if (completedStations.includes(id)) return;
    const q = questions.find(item => item.id === id);
    if (!q) return;
    setActiveStationId(id);
    initStationInteraction(q);
    setView('student_quiz');
  };

  const submitAnswer = (isCorrect) => {
    const currentQ = questions.find(q => q.id === activeStationId);
    if (isCorrect) {
      playSound('correct');
      setScore(prev => prev + (currentQ.coinReward || 20));
      setCompletedStations(prev => [...prev, activeStationId]);
      setView('success_transition');
    } else {
      playSound('wrong');
      setScore(prev => Math.max(0, prev - wrongPenalty));
      setView('wrong_transition');
    }
  };

  const handleSubmitOrdering = () => {
    const currentQ = questions.find(q => q.id === activeStationId);
    if (!currentQ) return;
    if (orderSelected.length !== (currentQ.items || []).length) {
      return alert('請把所有卡片都排進順序裡再送出喔！');
    }
    const isCorrect = orderSelected.every((item, idx) => item.text === currentQ.items[idx]);
    submitAnswer(isCorrect);
  };

  const handleSelectMatchRight = (rightItemIdx) => {
    if (selectedLeftIdx === null) return;
    setMatchedPairs(prev => {
      const next = { ...prev };
      // 移除先前已經連到同一個右邊項目的配對
      Object.keys(next).forEach(k => {
        if (next[k] === rightItemIdx) delete next[k];
      });
      next[selectedLeftIdx] = rightItemIdx;
      return next;
    });
    setSelectedLeftIdx(null);
  };

  const handleSubmitMatching = () => {
    const currentQ = questions.find(q => q.id === activeStationId);
    if (!currentQ) return;
    const total = (currentQ.pairs || []).length;
    if (Object.keys(matchedPairs).length !== total) {
      return alert('請把每一組都配對完成再送出喔！');
    }
    const isCorrect = Object.entries(matchedPairs).every(([lIdx, rIdx]) => Number(lIdx) === Number(rIdx));
    submitAnswer(isCorrect);
  };

  const goNextFromSuccess = () => {
    if (completedStations.length >= questions.length) {
      setFinalGacha(gachaList[Math.floor(Math.random() * gachaList.length)]);
      const customReward = studentRewards.find(r => r.id === studentInfo.id);
      const feedback = customReward || {
        text: `${studentInfo.name}，你展現了超棒的尋寶精神，成功將寶藏帶回海盜船！繼續保持喔！`,
        image: "https://images.unsplash.com/photo-1596701053887-fdf051a37c04?q=80&w=800&auto=format&fit=crop"
      };
      setStudentFeedback(feedback);
      setView('result');
    } else {
      setView('student_map');
    }
  };

  // ==========================================
  // 教師後台管理邏輯 (每次儲存自動同步 Supabase)
  // ==========================================
  const handleAdminLogin = (e) => {
    e.preventDefault();
    if (adminPasswordInput === 'wunan') {
      setView('admin');
      setAdminPasswordInput('');
    } else {
      alert("密碼錯誤！");
      setAdminPasswordInput('');
    }
  };

  const handleUpdateTheme = async (e) => {
    e.preventDefault();
    const updated = { main: editMainTitle, sub: editSubTitle };
    setThemeSettings(updated);
    await syncAllToCloud({ themeSettings: updated });
    alert('✅ 主題名稱已儲存並同步！');
  };

  const handleUpdateIntro = async (e) => {
    e.preventDefault();
    const updated = {
      title: editIntroTitle || INITIAL_INTRO.title,
      image: editIntroImage || INITIAL_INTRO.image,
      content: editIntroContent || INITIAL_INTRO.content
    };
    setIntroSettings(updated);
    await syncAllToCloud({ introSettings: updated });
    alert('✅ 情境解說畫面已儲存並同步！');
  };

  const handlePenaltyChange = async (val) => {
    const num = Math.max(0, Number(val) || 0);
    setWrongPenalty(num);
    await syncAllToCloud({ wrongPenalty: num });
  };

  const resetQuestionForm = () => {
    setEditingQuestionId(null);
    setQType('multiple-choice');
    setNewTitle(''); setNewTag(''); setNewImage(''); setNewDesc('');
    setNewOptions(['', '', '', '']); setNewMCQAnswer(0);
    setNewFillAnswer(''); setNewOrderText('');
    setNewMatchPairs([{ left: '', right: '' }, { left: '', right: '' }, { left: '', right: '' }, { left: '', right: '' }]);
    setNewCoin(20); setNewSuccMsg(''); setNewSuccImg('');
  };

  const handleStartEditQuestion = (q) => {
    setEditingQuestionId(q.id);
    setQType(q.type || 'multiple-choice');
    setNewTitle(q.title || '');
    setNewTag(q.tag || '');
    setNewImage(q.image || '');
    setNewDesc(q.description || '');
    setNewOptions(q.type === 'multiple-choice' && q.options?.length === 4 ? [...q.options] : ['', '', '', '']);
    setNewMCQAnswer(q.type === 'multiple-choice' ? Number(q.answer) || 0 : 0);
    setNewFillAnswer(q.type === 'fill-in' ? String(q.answer || '') : '');
    setNewOrderText(q.type === 'ordering' ? (q.items || []).join('\n') : '');
    if (q.type === 'matching') {
      const filled = [...(q.pairs || [])];
      while (filled.length < 4) filled.push({ left: '', right: '' });
      setNewMatchPairs(filled.slice(0, 4));
    } else {
      setNewMatchPairs([{ left: '', right: '' }, { left: '', right: '' }, { left: '', right: '' }, { left: '', right: '' }]);
    }
    setNewCoin(q.coinReward ?? 20);
    setNewSuccMsg(q.successMessage || '');
    setNewSuccImg(q.successImage || '');
    questionFormRef.current?.scrollIntoView({ behavior: 'smooth', block: 'center' });
  };

  const handleSaveQuestion = async (e) => {
    e.preventDefault();
    if (!newTitle.trim() || !newDesc.trim()) return alert('請填寫關卡名稱與題目描述！');

    const qData = {
      id: editingQuestionId || Date.now(),
      title: newTitle.trim(),
      tag: newTag.trim() || "一般測驗",
      image: newImage.trim() || "https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?q=80&w=800",
      description: newDesc.trim(),
      type: qType,
      coinReward: Number(newCoin) || 20,
      successMessage: newSuccMsg.trim() || "恭喜答對，繼續保持！",
      successImage: newSuccImg.trim() || "https://images.unsplash.com/photo-1579546929518-9e396f3cc809?q=80&w=800"
    };

    if (qType === 'multiple-choice') {
      qData.options = [...newOptions];
      qData.answer = Number(newMCQAnswer);
    } else if (qType === 'fill-in') {
      if (!newFillAnswer.trim()) return alert('請輸入填充題正確解答！');
      qData.answer = newFillAnswer.trim();
    } else if (qType === 'ordering') {
      const parsedItems = newOrderText.split('\n').map(s => s.trim()).filter(Boolean);
      if (parsedItems.length < 2) return alert('排列組合題請至少輸入 2 行項目（每行一項，依正確順序填寫）！');
      qData.items = parsedItems;
    } else if (qType === 'matching') {
      const validPairs = newMatchPairs.filter(p => p.left.trim() && p.right.trim()).map(p => ({ left: p.left.trim(), right: p.right.trim() }));
      if (validPairs.length < 2) return alert('連連看題型請至少填寫 2 組配對！');
      qData.pairs = validPairs;
    }

    const updatedList = editingQuestionId
      ? questions.map(q => q.id === editingQuestionId ? qData : q)
      : [...questions, qData];

    setQuestions(updatedList);
    await syncAllToCloud({ questions: updatedList });
    alert(editingQuestionId ? '✅ 關卡修改已同步！' : '✅ 新關卡已新增並同步！');
    resetQuestionForm();
  };

  const handleDeleteQ = async (id) => {
    if (questions.length <= 1) return alert('至少需保留一個關卡！');
    if (editingQuestionId === id) resetQuestionForm();
    const updatedList = questions.filter(q => q.id !== id);
    setQuestions(updatedList);
    await syncAllToCloud({ questions: updatedList });
  };

  const handleAddGacha = async (e) => {
    e.preventDefault();
    if (!newGachaName.trim()) return;
    const updated = [...gachaList, { id: Date.now(), name: newGachaName.trim(), emoji: newGachaEmoji || '🎁' }];
    setGachaList(updated);
    setNewGachaName('');
    await syncAllToCloud({ gachaList: updated });
  };

  const handleDeleteGacha = async (id) => {
    if (gachaList.length <= 1) return alert('至少留一個盲盒');
    const updated = gachaList.filter(x => x.id !== id);
    setGachaList(updated);
    await syncAllToCloud({ gachaList: updated });
  };

  const resetRewardForm = () => {
    setEditingRewardId(null);
    setNewRewardId(''); setNewRewardAvatar(''); setNewRewardText(''); setNewRewardImage('');
  };

  const handleStartEditReward = (r) => {
    setEditingRewardId(r.id);
    setNewRewardId(r.id);
    setNewRewardAvatar(r.avatar || '');
    setNewRewardText(r.text || '');
    setNewRewardImage(r.image || '');
    rewardFormRef.current?.scrollIntoView({ behavior: 'smooth', block: 'center' });
  };

  const handleSaveStudentReward = async (e) => {
    e.preventDefault();
    if (!newRewardId.trim() || !newRewardText.trim()) return alert("請輸入座號與專屬評語！");
    const cleanId = newRewardId.trim();
    const newRewardObj = {
      id: cleanId,
      avatar: newRewardAvatar.trim() || DEFAULT_AVATAR,
      text: newRewardText.trim(),
      image: newRewardImage.trim() || "https://images.unsplash.com/photo-1596701053887-fdf051a37c04?q=80&w=800&auto=format&fit=crop"
    };

    let updated;
    if (editingRewardId) {
      updated = studentRewards
        .filter(r => r.id !== editingRewardId && r.id !== cleanId)
        .concat(newRewardObj)
        .sort((a, b) => a.id.localeCompare(b.id, undefined, { numeric: true }));
    } else {
      const idx = studentRewards.findIndex(r => r.id === cleanId);
      if (idx >= 0) {
        updated = [...studentRewards];
        updated[idx] = newRewardObj;
      } else {
        updated = [...studentRewards, newRewardObj].sort((a, b) => a.id.localeCompare(b.id, undefined, { numeric: true }));
      }
    }
    setStudentRewards(updated);
    await syncAllToCloud({ studentRewards: updated });
    alert(`✅ 座號 ${cleanId} 的大頭貼與獎勵已儲存並同步！`);
    resetRewardForm();
  };

  const handleDeleteReward = async (id) => {
    if (editingRewardId === id) resetRewardForm();
    const updated = studentRewards.filter(sr => sr.id !== id);
    setStudentRewards(updated);
    await syncAllToCloud({ studentRewards: updated });
  };

  const currentQ = questions.find(q => q.id === activeStationId);
  const currentDomain = typeof window !== 'undefined' ? window.location.origin : 'https://wunan.vercel.app';
  const qrCodeUrl = `https://api.qrserver.com/v1/create-qr-code/?size=250x250&data=${encodeURIComponent(currentDomain)}`;
  const isStudentActiveView = ['student_intro', 'student_map', 'student_quiz', 'success_transition', 'wrong_transition', 'result'].includes(view);

  return (
    <div className="min-h-screen bg-stone-950 text-stone-100 flex flex-col items-center justify-center p-4 sm:p-6 pt-24 sm:pt-10 relative overflow-x-hidden font-sans selection:bg-amber-500 selection:text-stone-900">
      
      {/* 🏴‍☠️ 海盜與寶藏沉浸式背景 🏴‍☠️ */}
      <div className="fixed inset-0 z-0 bg-cover bg-center bg-no-repeat bg-fixed" style={{ backgroundImage: `url('https://images.unsplash.com/photo-1519074069444-1ba4fff66d16?q=80&w=1920&auto=format&fit=crop')` }}></div>
      <div className="fixed inset-0 z-0 bg-stone-950/70 backdrop-blur-[1px]"></div>
      <div className="fixed inset-0 z-0 bg-[radial-gradient(circle_at_50%_50%,rgba(217,119,6,0.15)_0%,rgba(12,8,5,0.9)_100%)]"></div>
      <div className="fixed top-1/4 left-1/4 w-[40rem] h-[40rem] bg-amber-600/15 rounded-full blur-[120px] pointer-events-none animate-pulse"></div>

      {/* 👤 左上方：學生專屬大頭貼 + 自訂名字 (登入後全程顯示) */}
      {isStudentActiveView && (
        <div className="fixed top-4 left-4 z-50 flex flex-col items-center bg-stone-900/85 backdrop-blur-md border-2 border-amber-500/60 rounded-2xl p-2.5 shadow-[0_0_20px_rgba(0,0,0,0.7)]">
          <img
            src={currentStudentAvatar}
            alt="學生大頭貼"
            className="w-16 h-16 sm:w-20 sm:h-20 rounded-full object-cover border-2 border-amber-400 shadow-md"
          />
          <div className="mt-1.5 text-base sm:text-lg font-black text-amber-300 tracking-wide px-2 text-center leading-tight">
            {studentInfo.name}
          </div>
          <div className="text-xs font-bold text-stone-400">#{studentInfo.id}</div>
        </div>
      )}

      {/* 🔊 右上方：尋寶解謎背景音樂開關 */}
      <button
        onClick={toggleBgm}
        className="fixed top-5 right-5 p-4 bg-stone-900/75 hover:bg-stone-800 border border-stone-600/60 rounded-full text-amber-400 hover:text-amber-300 transition-all duration-300 shadow-[0_0_15px_rgba(0,0,0,0.6)] backdrop-blur-md z-50"
        title="背景音樂開關"
      >
        {isBgmPlaying ? <Volume2 className="w-7 h-7" /> : <VolumeX className="w-7 h-7 text-stone-500" />}
      </button>

      {/* ⚙️ 右下角：低調的教師後台設定按鈕 */}
      {view === 'home' && (
        <button onClick={() => setView('admin_login')} className="fixed bottom-6 right-6 p-4 bg-stone-900/60 hover:bg-stone-800 border border-stone-600/50 rounded-full text-stone-400 hover:text-amber-400 transition-all duration-300 shadow-[0_0_15px_rgba(0,0,0,0.6)] backdrop-blur-md z-50 group" title="系統管理">
          <Settings className="w-7 h-7 group-hover:rotate-90 transition-transform duration-500" />
        </button>
      )}

      <div className="relative z-10 w-full max-w-4xl">

        {/* ==================== 1. 首頁大廳 ==================== */}
        {view === 'home' && (
          <div className="bg-stone-900/85 backdrop-blur-xl border border-amber-900/50 rounded-3xl p-8 sm:p-14 shadow-[0_0_60px_rgba(0,0,0,0.8)] text-center max-w-3xl mx-auto">
            <div className="inline-flex items-center gap-2 px-6 py-2.5 rounded-full bg-amber-900/40 border border-amber-700/50 text-amber-400 text-base font-bold tracking-widest uppercase mb-6 shadow-inner">
              <Anchor className="w-5 h-5 animate-pulse" /> 探險尋寶特攻隊
            </div>
            <h1 className="text-4xl sm:text-6xl font-black tracking-tight text-transparent bg-clip-text bg-gradient-to-br from-amber-100 via-amber-200 to-yellow-600 drop-shadow-md mb-6 leading-tight">
              {themeSettings.main}<br />{themeSettings.sub}
            </h1>
            <p className="text-stone-200 text-xl sm:text-2xl font-medium mb-10 max-w-xl mx-auto leading-relaxed">
              勇敢的小海盜們！解開隱藏在各個島嶼的謎題，蒐集金幣，抽取專屬於你的神祕盲盒寶物吧！
            </p>
            <div className="flex justify-center max-w-lg mx-auto">
              <button onClick={handleStartGame} className="flex items-center justify-center gap-3 bg-gradient-to-b from-amber-500 to-amber-700 hover:from-amber-400 hover:to-amber-600 text-stone-950 font-black py-5 px-12 rounded-2xl text-2xl transition-transform hover:scale-[1.03] shadow-lg shadow-amber-900/40 animate-bounce">
                <Key className="w-7 h-7" /> 登船出發尋寶
              </button>
            </div>
          </div>
        )}

        {/* ==================== 2. 教師後台密碼登入 ==================== */}
        {view === 'admin_login' && (
          <div className="bg-stone-900/90 backdrop-blur-xl border border-amber-900/50 rounded-3xl p-8 sm:p-10 shadow-2xl text-center max-w-md mx-auto">
            <div className="bg-rose-900/30 w-20 h-20 mx-auto rounded-full flex items-center justify-center mb-5 border border-rose-500/30">
              <Lock className="w-10 h-10 text-rose-400" />
            </div>
            <h2 className="text-3xl font-black text-stone-100 mb-2">船長安全鎖</h2>
            <p className="text-lg text-stone-400 mb-8">請輸入船長專屬密碼進入管理室</p>
            <form onSubmit={handleAdminLogin} className="space-y-4">
              <input type="password" placeholder="請輸入密碼..." value={adminPasswordInput} onChange={e => setAdminPasswordInput(e.target.value)} className="w-full bg-stone-950 border border-stone-700 rounded-xl p-4 text-stone-100 text-center text-2xl focus:outline-none focus:border-rose-500 font-bold tracking-widest" />
              <button type="submit" className="w-full bg-rose-700 hover:bg-rose-600 text-stone-50 font-bold py-4 rounded-xl text-xl transition-transform hover:scale-[1.02] shadow-lg">解鎖進入</button>
            </form>
            <button onClick={() => setView('home')} className="mt-6 text-base font-medium text-stone-400 hover:text-stone-200">返回甲板首頁</button>
          </div>
        )}

        {/* ==================== 3. 學生登入 ==================== */}
        {view === 'login' && (
          <div className="bg-stone-900/90 backdrop-blur-xl border border-amber-900/50 rounded-3xl p-8 sm:p-12 shadow-2xl text-center max-w-lg mx-auto">
            <div className="bg-stone-800 w-24 h-24 mx-auto rounded-full flex items-center justify-center mb-5 border border-stone-600 shadow-inner">
              <Compass className="w-12 h-12 text-amber-500" />
            </div>
            <h2 className="text-3xl sm:text-4xl font-black text-stone-100 mb-3">小海盜報到處</h2>
            <p className="text-lg text-stone-300 mb-8">請輸入你的座號與姓名，領取專屬尋寶圖</p>
            <form onSubmit={handleLogin} className="space-y-5">
              <input type="text" placeholder="你的座號 (例如: 01)" value={studentInfo.id} onChange={e => setStudentInfo({ ...studentInfo, id: e.target.value })} className="w-full bg-stone-950 border-2 border-stone-700 rounded-2xl p-5 text-stone-100 text-center text-2xl focus:outline-none focus:border-amber-500 font-bold" />
              <input type="text" placeholder="你的姓名 (例如: 沛均)" value={studentInfo.name} onChange={e => setStudentInfo({ ...studentInfo, name: e.target.value })} className="w-full bg-stone-950 border-2 border-stone-700 rounded-2xl p-5 text-stone-100 text-center text-2xl focus:outline-none focus:border-amber-500 font-bold" />
              <button type="submit" className="w-full bg-amber-600 hover:bg-amber-500 text-stone-50 font-black py-5 rounded-2xl text-2xl transition-transform hover:scale-[1.02] shadow-lg mt-4">確認登錄，展開地圖</button>
            </form>
          </div>
        )}

        {/* ==================== 3.5 學生情境解說畫面 ==================== */}
        {view === 'student_intro' && (
          <div className="bg-stone-900/95 backdrop-blur-xl border border-amber-900/50 rounded-3xl p-8 sm:p-12 shadow-2xl text-center max-w-3xl mx-auto animate-[fade-in_0.8s_ease-out]">
            <img src={introSettings.image} alt="情境解說圖" className="w-full h-56 sm:h-72 object-cover rounded-2xl border-2 border-amber-500/50 shadow-lg mb-6" />
            <h2 className="text-3xl sm:text-4xl font-black text-amber-400 mb-5">{introSettings.title}</h2>
            <div className="bg-stone-800/80 border border-amber-600/40 rounded-2xl p-6 sm:p-8 shadow-inner text-amber-100 text-left relative mb-8 leading-relaxed text-xl sm:text-2xl">
              <p className="mb-4">親愛的 <strong className="text-white">{studentInfo.name}</strong>：</p>
              <p className="whitespace-pre-line">{introSettings.content}</p>
            </div>
            <button onClick={() => setView('student_map')} className="bg-gradient-to-r from-amber-500 to-yellow-500 text-stone-950 font-black py-5 px-12 rounded-2xl text-2xl transition-transform hover:scale-[1.03] shadow-[0_10px_25px_rgba(245,158,11,0.4)] flex items-center gap-3 mx-auto">
              開啟航海地圖 <ArrowRight className="w-7 h-7" />
            </button>
          </div>
        )}

        {/* ==================== 4. 尋寶地圖 (任選關卡) ==================== */}
        {view === 'student_map' && (
          <div className="bg-stone-900/90 backdrop-blur-xl border border-amber-900/50 rounded-3xl p-6 sm:p-10 shadow-2xl relative">
            <div className="flex flex-wrap justify-between items-center gap-3 mb-8 border-b border-stone-800 pb-4">
              <div className="text-stone-200 font-bold text-xl">航海士：<span className="text-amber-400 text-2xl">{studentInfo.name}</span></div>
              <div className="flex items-center gap-4">
                <span className="text-base sm:text-lg font-bold px-4 py-2 bg-stone-800/80 text-stone-200 rounded-xl border border-stone-700">
                  進度 {completedStations.length} / {questions.length}
                </span>
                <span className="text-base sm:text-lg font-black px-4 py-2 bg-gradient-to-r from-amber-500 to-yellow-500 text-stone-950 rounded-xl shadow-md flex items-center gap-2">
                  <Coins className="w-5 h-5" /> 金幣 {score}
                </span>
              </div>
            </div>

            <h2 className="text-3xl sm:text-4xl font-black text-stone-50 mb-3 flex items-center gap-3">
               選擇你要挑戰的島嶼
            </h2>
            <p className="text-stone-300 mb-8 text-lg">點擊還沒完成的島嶼開始挑戰，全部通關就能開啟最終寶藏！</p>

            <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-5">
              {questions.map((q) => {
                const isDone = completedStations.includes(q.id);
                return (
                  <button
                    key={q.id}
                    onClick={() => handleSelectStation(q.id)}
                    disabled={isDone}
                    className={`relative rounded-2xl overflow-hidden text-left transition-all duration-300 border-2 ${isDone ? 'border-stone-800 opacity-60 cursor-not-allowed' : 'border-amber-700/60 hover:border-amber-400 hover:scale-[1.03] shadow-xl group'}`}
                  >
                    <div className="h-40 w-full bg-cover bg-center" style={{ backgroundImage: `url('${q.image}')` }}></div>
                    <div className="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/65 to-transparent"></div>
                    <div className="absolute bottom-0 left-0 right-0 p-4">
                      <div className="text-sm font-bold text-amber-400 mb-1">{q.tag}</div>
                      <div className="font-black text-stone-100 truncate text-xl">{q.title}</div>
                      <div className="flex items-center gap-1.5 text-base text-yellow-400 mt-1.5 font-black">
                        <Coins className="w-4 h-4" /> {q.coinReward} 金幣
                      </div>
                    </div>
                    {isDone && (
                      <div className="absolute inset-0 bg-stone-950/75 backdrop-blur-[2px] flex flex-col items-center justify-center">
                        <div className="bg-emerald-500/20 p-3 rounded-full border border-emerald-500/50 mb-2">
                          <Check className="w-10 h-10 text-emerald-400" />
                        </div>
                        <span className="text-emerald-400 font-black text-xl">已通關</span>
                      </div>
                    )}
                  </button>
                );
              })}
            </div>
          </div>
        )}

        {/* ==================== 5. 闖關測驗 UI (支援 4 種題型) ==================== */}
        {view === 'student_quiz' && currentQ && (
          <div className="bg-stone-900/95 border border-amber-900/50 rounded-3xl overflow-hidden shadow-2xl max-w-3xl mx-auto">
            <div className="h-56 sm:h-72 w-full relative group">
              <div className="absolute inset-0 bg-cover bg-center" style={{ backgroundImage: `url('${currentQ.image}')` }}></div>
              <div className="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/20 to-transparent"></div>
              <div className="absolute top-4 left-4 right-4 flex justify-between items-center z-10">
                <button onClick={() => setView('student_map')} className="text-base font-bold px-4 py-2 bg-stone-900/85 text-stone-200 rounded-xl border border-stone-700 backdrop-blur-md flex items-center gap-1.5 hover:text-amber-400">
                  <ArrowLeft className="w-5 h-5" /> 返回地圖
                </button>
                <span className="text-base font-black px-4 py-2 bg-gradient-to-r from-amber-500 to-yellow-500 text-stone-950 rounded-xl shadow-md flex items-center gap-1.5">
                  <Coins className="w-5 h-5" /> 金幣 {score}
                </span>
              </div>
            </div>

            <div className="p-6 sm:p-10 relative z-20 -mt-6">
              <div className="inline-block px-4 py-1.5 rounded-lg bg-stone-800 border border-stone-700 text-amber-400 text-base font-bold mb-4">{currentQ.tag}</div>
              <h2 className="text-3xl sm:text-4xl font-black text-stone-50 mb-4">{currentQ.title}</h2>
              <p className="text-stone-100 text-xl sm:text-2xl leading-relaxed mb-8 bg-stone-800/60 p-6 rounded-2xl border border-stone-700/60 font-medium">
                {currentQ.description}
              </p>

              {/* 題型 1：選擇題 */}
              {currentQ.type === 'multiple-choice' && (
                <div className="space-y-4">
                  {currentQ.options.map((opt, idx) => (
                    <button key={idx} onClick={() => submitAnswer(idx === currentQ.answer)} className="w-full text-left p-5 rounded-2xl font-bold text-xl sm:text-2xl bg-stone-800 hover:bg-stone-700 border-2 border-stone-700 hover:border-amber-500 text-stone-100 transition-all flex items-center gap-4 group">
                      <span className="w-11 h-11 rounded-xl bg-stone-900 flex items-center justify-center text-xl font-black border border-stone-700 group-hover:bg-amber-500/20 group-hover:text-amber-400 group-hover:border-amber-500 shrink-0">{String.fromCharCode(65 + idx)}</span>
                      <span>{opt}</span>
                    </button>
                  ))}
                </div>
              )}

              {/* 題型 2：填充題 */}
              {currentQ.type === 'fill-in' && (
                <form onSubmit={(e) => { e.preventDefault(); if (fillInText.trim()) submitAnswer(fillInText.trim() === currentQ.answer); }} className="flex flex-col sm:flex-row gap-4">
                  <input type="text" value={fillInText} onChange={e => setFillInText(e.target.value)} placeholder="請輸入你的答案..." className="flex-1 bg-stone-950 border-2 border-stone-700 rounded-2xl p-5 text-stone-100 text-2xl focus:outline-none focus:border-amber-500 font-bold" />
                  <button type="submit" className="bg-amber-600 hover:bg-amber-500 text-stone-50 font-black px-10 py-5 rounded-2xl text-2xl shadow-lg whitespace-nowrap">送出答案</button>
                </form>
              )}

              {/* 題型 3：排列組合 */}
              {currentQ.type === 'ordering' && (
                <div className="space-y-6">
                  <div className="bg-stone-950/80 border-2 border-dashed border-amber-500/50 rounded-2xl p-5">
                    <div className="flex justify-between items-center mb-3">
                      <span className="text-lg font-bold text-amber-400">你的排列順序（點卡片可放回）：</span>
                      <button type="button" onClick={() => initStationInteraction(currentQ)} className="text-sm text-stone-400 hover:text-amber-300 flex items-center gap-1 font-bold">
                        <RotateCcw className="w-4 h-4" /> 重新排列
                      </button>
                    </div>
                    {orderSelected.length === 0 ? (
                      <div className="text-stone-500 text-lg py-4 text-center">請點擊下方的卡片依序排入這裡</div>
                    ) : (
                      <div className="flex flex-wrap gap-3">
                        {orderSelected.map((item, idx) => (
                          <button
                            key={item.id}
                            type="button"
                            onClick={() => {
                              setOrderSelected(prev => prev.filter(x => x.id !== item.id));
                              setOrderPool(prev => [...prev, item]);
                            }}
                            className="bg-amber-500 text-stone-950 font-black text-xl sm:text-2xl px-5 py-3 rounded-xl shadow-md flex items-center gap-2 hover:bg-amber-400"
                          >
                            <span className="w-7 h-7 rounded-full bg-stone-950/20 text-base flex items-center justify-center">{idx + 1}</span>
                            {item.text}
                          </button>
                        ))}
                      </div>
                    )}
                  </div>

                  <div className="flex flex-wrap gap-3 justify-center">
                    {orderPool.map((item) => (
                      <button
                        key={item.id}
                        type="button"
                        onClick={() => {
                          setOrderPool(prev => prev.filter(x => x.id !== item.id));
                          setOrderSelected(prev => [...prev, item]);
                        }}
                        className="bg-stone-800 hover:bg-stone-700 border-2 border-stone-600 hover:border-amber-400 text-stone-100 font-bold text-xl sm:text-2xl px-6 py-4 rounded-2xl shadow-md transition-transform hover:scale-105"
                      >
                        {item.text}
                      </button>
                    ))}
                  </div>

                  <button type="button" onClick={handleSubmitOrdering} className="w-full bg-amber-600 hover:bg-amber-500 text-stone-50 font-black py-5 rounded-2xl text-2xl shadow-lg">
                    確認排列順序
                  </button>
                </div>
              )}

              {/* 題型 4：連連看 */}
              {currentQ.type === 'matching' && (
                <div className="space-y-6">
                  <div className="text-lg text-amber-300 font-bold text-center">
                    先點「左邊」一項，再點「右邊」配對的項目！
                  </div>
                  <div className="grid grid-cols-2 gap-4 sm:gap-8">
                    <div className="space-y-3">
                      {matchLeftItems.map((item) => {
                        const isPaired = matchedPairs[item.idx] !== undefined;
                        const isSelected = selectedLeftIdx === item.idx;
                        const colorCls = isPaired ? PAIR_COLORS[item.idx % PAIR_COLORS.length] : 'bg-stone-800 border-stone-700 text-stone-100';
                        return (
                          <button
                            key={item.idx}
                            type="button"
                            onClick={() => setSelectedLeftIdx(item.idx)}
                            className={`w-full p-4 sm:p-5 rounded-2xl border-2 text-xl sm:text-2xl font-bold transition-all flex items-center justify-between ${colorCls} ${isSelected ? 'ring-4 ring-amber-400 scale-[1.03]' : ''}`}
                          >
                            <span>{item.text}</span>
                            {isPaired && <span className="text-sm font-black px-2 py-0.5 rounded-full bg-stone-950/50">#{item.idx + 1}</span>}
                          </button>
                        );
                      })}
                    </div>
                    <div className="space-y-3">
                      {matchRightItems.map((item) => {
                        const pairedLeftKey = Object.keys(matchedPairs).find(k => matchedPairs[k] === item.idx);
                        const isPaired = pairedLeftKey !== undefined;
                        const colorCls = isPaired ? PAIR_COLORS[Number(pairedLeftKey) % PAIR_COLORS.length] : 'bg-stone-800 border-stone-700 text-stone-100 hover:border-amber-400';
                        return (
                          <button
                            key={item.idx}
                            type="button"
                            onClick={() => handleSelectMatchRight(item.idx)}
                            className={`w-full p-4 sm:p-5 rounded-2xl border-2 text-xl sm:text-2xl font-bold transition-all flex items-center justify-between ${colorCls}`}
                          >
                            {isPaired && <span className="text-sm font-black px-2 py-0.5 rounded-full bg-stone-950/50">#{Number(pairedLeftKey) + 1}</span>}
                            <span className="ml-auto">{item.text}</span>
                          </button>
                        );
                      })}
                    </div>
                  </div>
                  <button type="button" onClick={handleSubmitMatching} className="w-full bg-amber-600 hover:bg-amber-500 text-stone-50 font-black py-5 rounded-2xl text-2xl shadow-lg">
                    確認配對結果
                  </button>
                </div>
              )}
            </div>
          </div>
        )}

        {/* ==================== 6. 答對畫面 ==================== */}
        {view === 'success_transition' && currentQ && (
          <div className="bg-stone-900/95 border border-emerald-500/30 rounded-3xl overflow-hidden shadow-[0_0_50px_rgba(16,185,129,0.15)] text-center relative animate-[fade-in_0.5s_ease-out] max-w-2xl mx-auto">
            <div className="h-64 w-full bg-cover bg-center" style={{ backgroundImage: `url('${currentQ.successImage}')` }}></div>
            <div className="p-8 sm:p-10 relative z-20 -mt-8 bg-gradient-to-b from-transparent to-stone-900 via-stone-900 pt-10">
              <div className="w-20 h-20 mx-auto bg-emerald-500 rounded-full flex items-center justify-center border-4 border-stone-900 shadow-xl -mt-20 mb-6 relative z-30">
                <CheckCircle className="w-10 h-10 text-stone-50" />
              </div>
              <h2 className="text-4xl font-black text-emerald-400 mb-4">挑戰成功！</h2>
              <p className="text-stone-100 text-xl sm:text-2xl font-medium bg-stone-800 p-6 rounded-2xl border border-stone-700 shadow-inner mb-8 leading-relaxed">
                {currentQ.successMessage}
              </p>
              <div className="inline-flex items-center gap-2 bg-amber-500/10 border border-amber-500/20 px-6 py-3 rounded-full mb-8">
                <Coins className="w-6 h-6 text-amber-500" />
                <span className="text-amber-400 font-black text-xl">獲得 {currentQ.coinReward || 20} 枚金幣</span>
              </div>
              <br />
              <button onClick={goNextFromSuccess} className="bg-emerald-600 hover:bg-emerald-500 text-white font-black py-5 px-12 rounded-2xl text-2xl shadow-lg flex items-center gap-3 mx-auto transition-transform hover:scale-[1.02]">
                {completedStations.length >= questions.length ? "領取最終寶藏！" : "返回地圖繼續探險"} <ArrowRight className="w-7 h-7" />
              </button>
            </div>
          </div>
        )}

        {/* ==================== 7. 答錯專屬畫面 ==================== */}
        {view === 'wrong_transition' && (
          <div className="bg-stone-900/95 border border-rose-500/50 rounded-3xl p-8 sm:p-12 shadow-[0_0_60px_rgba(244,63,94,0.2)] text-center relative animate-[shake_0.5s_ease-in-out] max-w-xl mx-auto">
            <div className="w-24 h-24 mx-auto bg-rose-500/20 rounded-full flex items-center justify-center mb-6 border-2 border-rose-500/40">
              <XCircle className="w-14 h-14 text-rose-500" />
            </div>
            <h2 className="text-4xl font-black text-stone-100 mb-4">哎呀！好像不對喔～</h2>
            <p className="text-stone-200 text-xl sm:text-2xl mb-8 max-w-md mx-auto leading-relaxed">
              海上探險難免會遇到大風大浪，再仔細看看題目，重新挑戰一次吧！
            </p>
            {wrongPenalty > 0 && (
              <div className="inline-flex items-center gap-2 bg-rose-950/50 border border-rose-900/50 px-6 py-3 rounded-full mb-8 text-lg">
                <AlertTriangle className="w-5 h-5 text-rose-400" />
                <span className="text-rose-300 font-bold">答錯掉落了 {wrongPenalty} 枚金幣</span>
              </div>
            )}
            <br />
            <button onClick={() => { if (currentQ) initStationInteraction(currentQ); setView('student_quiz'); }} className="bg-rose-600 hover:bg-rose-500 text-white font-black py-5 px-14 rounded-2xl text-2xl shadow-lg transition-transform hover:scale-[1.02]">
              再試一次
            </button>
          </div>
        )}

        {/* ==================== 8. 結算與專屬直式獎勵畫面 ==================== */}
        {view === 'result' && (
          <div className="bg-stone-900/90 backdrop-blur-xl border border-amber-900/50 rounded-3xl p-6 sm:p-12 shadow-2xl text-center max-w-2xl mx-auto">
            <h2 className="text-3xl sm:text-4xl font-black text-stone-100 mb-3">所有島嶼探索完成！</h2>
            <div className="text-stone-200 text-xl mb-8 font-bold">總共蒐集到了 <span className="text-amber-400 font-black text-4xl mx-2">{score}</span> 枚金幣</div>

            {studentFeedback && (
              <div className="mb-8">
                {/* ★ 直式大圖預留位 (3:4 直式比例) ★ */}
                <div className="w-full max-w-sm mx-auto aspect-[3/4] rounded-3xl overflow-hidden border-4 border-amber-500/70 shadow-[0_0_40px_rgba(245,158,11,0.3)] mb-6 bg-stone-950">
                  <img src={studentFeedback.image} alt="專屬直式獎勵圖" className="w-full h-full object-cover" />
                </div>
                <div className="bg-stone-800/85 border border-amber-600/40 rounded-2xl p-6 shadow-inner text-amber-100 text-left relative">
                  <div className="absolute -top-4 left-5 bg-amber-600 text-sm font-bold px-4 py-1 rounded-lg text-white shadow-md flex items-center gap-1.5">
                    <Anchor className="w-4 h-4" /> 船長的話
                  </div>
                  <p className="mt-2 leading-relaxed text-xl sm:text-2xl font-medium">
                    {studentFeedback.text}
                  </p>
                </div>
              </div>
            )}

            <div className="bg-gradient-to-br from-stone-800 to-stone-900 border border-stone-700 rounded-3xl p-8 mb-8 relative shadow-inner">
              <div className="absolute -top-4 left-1/2 -translate-x-1/2 bg-amber-600 text-stone-50 text-base font-bold px-5 py-1.5 rounded-full flex items-center gap-1.5"><Gift className="w-5 h-5" /> 通關專屬盲盒</div>
              <p className="text-stone-300 text-lg mb-4 mt-3">恭喜 {studentInfo.name} 抽中神秘大獎：</p>
              <div className="text-7xl mb-4 animate-bounce">{finalGacha?.emoji}</div>
              <div className="text-3xl font-black text-transparent bg-clip-text bg-gradient-to-r from-amber-300 to-yellow-500">{finalGacha?.name}</div>
            </div>

            <button onClick={() => setView('home')} className="bg-stone-800 hover:bg-stone-700 border border-stone-600 text-stone-100 font-bold py-4 px-12 rounded-2xl text-xl transition-colors">
              返回甲板首頁
            </button>
          </div>
        )}

        {/* ==================== 9. 教師後台管理中心 ==================== */}
        {view === 'admin' && (
          <div className="bg-stone-900/95 backdrop-blur-xl border border-amber-900/50 rounded-3xl p-6 sm:p-8 shadow-2xl">
            <div className="flex flex-wrap justify-between items-center gap-3 mb-8 pb-4 border-b border-stone-800">
              <button onClick={() => setView('home')} className="text-stone-300 hover:text-stone-100 flex items-center gap-2 font-bold text-lg">
                <ArrowLeft className="w-5 h-5" /> 登出後台
              </button>
              <h2 className="text-2xl font-black text-stone-100 flex items-center gap-2">
                <Settings className="w-6 h-6 text-amber-500" /> 船長管理室
              </h2>
              <div className="flex items-center gap-2">
                {cloudStatus === 'synced' && (
                  <span className="text-sm font-bold px-3 py-1.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 flex items-center gap-1.5">
                    <Cloud className="w-4 h-4" /> 雲端已同步
                  </span>
                )}
                {cloudStatus === 'syncing' && (
                  <span className="text-sm font-bold px-3 py-1.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/40 flex items-center gap-1.5">
                    <RefreshCw className="w-4 h-4 animate-spin" /> 同步中...
                  </span>
                )}
                {cloudStatus === 'local' && (
                  <span className="text-sm font-bold px-3 py-1.5 rounded-full bg-stone-800 text-stone-400 border border-stone-700 flex items-center gap-1.5">
                    <CloudOff className="w-4 h-4" /> 本機模式
                  </span>
                )}
                {cloudStatus === 'error' && (
                  <span className="text-sm font-bold px-3 py-1.5 rounded-full bg-rose-500/20 text-rose-300 border border-rose-500/40 flex items-center gap-1.5">
                    <CloudOff className="w-4 h-4" /> 同步失敗
                  </span>
                )}
              </div>
            </div>

            {/* 學生登入 QRCode */}
            <div className="mb-10 bg-gradient-to-r from-stone-950 to-stone-900 border border-stone-700 rounded-2xl p-6 shadow-inner flex flex-col sm:flex-row items-center justify-between gap-6">
              <div className="text-left flex-1">
                <h3 className="font-bold text-emerald-400 text-xl flex items-center gap-2 mb-2">
                  <QrCode className="w-6 h-6" /> 學生登入 QR Code
                </h3>
                <p className="text-base text-stone-300 mb-3">學生用平板掃描右方 QR Code 即可直接進入闖關！</p>
                <code className="bg-stone-800 px-3 py-1.5 rounded text-stone-200 text-sm border border-stone-700 select-all">{currentDomain}</code>
              </div>
              <div className="bg-white p-2.5 rounded-xl shrink-0">
                <img src={qrCodeUrl} alt="登入 QR Code" className="w-36 h-36" />
              </div>
            </div>

            {/* 自訂主題名稱 */}
            <div className="mb-10 bg-stone-950/50 border border-stone-800 rounded-2xl p-6">
              <h3 className="font-bold text-amber-400 text-xl flex items-center gap-2 mb-4 border-l-4 border-amber-500 pl-3">
                <Type className="w-5 h-5" /> 遊戲主題名稱設定
              </h3>
              <form onSubmit={handleUpdateTheme} className="space-y-4">
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label className="text-sm text-stone-300 mb-1 block">主標題</label>
                    <input type="text" value={editMainTitle} onChange={e => setEditMainTitle(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3.5 text-stone-100 text-base outline-none focus:border-amber-500" />
                  </div>
                  <div>
                    <label className="text-sm text-stone-300 mb-1 block">副標題</label>
                    <input type="text" value={editSubTitle} onChange={e => setEditSubTitle(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3.5 text-stone-100 text-base outline-none focus:border-amber-500" />
                  </div>
                </div>
                <button type="submit" className="bg-amber-600 hover:bg-amber-500 text-stone-50 font-bold py-3 px-6 rounded-xl text-base">儲存主題名稱</button>
              </form>
            </div>

            {/* 情境解說畫面設定 */}
            <div className="mb-10 bg-stone-950/50 border border-stone-800 rounded-2xl p-6">
              <h3 className="font-bold text-purple-400 text-xl flex items-center gap-2 mb-4 border-l-4 border-purple-500 pl-3">
                <ImageIcon className="w-5 h-5" /> 情境解說畫面設定（簡介與圖片）
              </h3>
              <form onSubmit={handleUpdateIntro} className="space-y-4">
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label className="text-sm text-stone-300 mb-1 block">情境標題</label>
                    <input type="text" value={editIntroTitle} onChange={e => setEditIntroTitle(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3.5 text-stone-100 text-base outline-none focus:border-purple-500" />
                  </div>
                  <div>
                    <label className="text-sm text-stone-300 mb-1 block">情境圖片網址 (URL)</label>
                    <input type="text" value={editIntroImage} onChange={e => setEditIntroImage(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3.5 text-stone-100 text-base outline-none focus:border-purple-500" />
                  </div>
                </div>
                <div>
                  <label className="text-sm text-stone-300 mb-1 block">情境簡介內容（支援換行）</label>
                  <textarea rows="4" value={editIntroContent} onChange={e => setEditIntroContent(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3.5 text-stone-100 text-base outline-none focus:border-purple-500 leading-relaxed" />
                </div>
                <button type="submit" className="bg-purple-600 hover:bg-purple-500 text-white font-bold py-3 px-6 rounded-xl text-base">儲存情境簡介與圖片</button>
              </form>
            </div>

            {/* 難度設定 */}
            <div className="mb-10 bg-stone-950/50 border border-stone-800 rounded-2xl p-6">
              <h3 className="font-bold text-rose-400 text-xl flex items-center gap-2 mb-4 border-l-4 border-rose-500 pl-3">
                <AlertTriangle className="w-5 h-5" /> 遊戲難度設定
              </h3>
              <div className="flex items-center justify-between gap-4">
                <div>
                  <div className="text-stone-100 font-bold text-lg mb-1">答錯扣除金幣數量</div>
                  <div className="text-sm text-stone-400">學生答錯時會扣除的金幣 (最低不低於 0)</div>
                </div>
                <input type="number" min="0" value={wrongPenalty} onChange={e => handlePenaltyChange(e.target.value)} className="w-28 bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-center text-xl font-bold outline-none focus:border-rose-500" />
              </div>
            </div>

            {/* 盲盒獎品管理 */}
            <div className="mb-10 bg-stone-950/50 border border-stone-800 rounded-2xl p-6">
              <h3 className="font-bold text-emerald-400 text-xl flex items-center gap-2 mb-4 border-l-4 border-emerald-500 pl-3">
                <Gift className="w-5 h-5" /> 盲盒獎品管理
              </h3>
              <form onSubmit={handleAddGacha} className="flex gap-3 mb-4">
                <input type="text" placeholder="Emoji" value={newGachaEmoji} onChange={e => setNewGachaEmoji(e.target.value)} className="w-20 bg-stone-900 border border-stone-700 rounded-xl p-3 text-center text-2xl outline-none focus:border-emerald-500" />
                <input type="text" placeholder="獎品名稱 (例：神秘皇冠)" value={newGachaName} onChange={e => setNewGachaName(e.target.value)} className="flex-1 bg-stone-900 border border-stone-700 rounded-xl p-3 text-base text-stone-100 outline-none focus:border-emerald-500" />
                <button type="submit" className="bg-emerald-600 hover:bg-emerald-500 px-6 rounded-xl text-base font-bold text-white">新增</button>
              </form>
              <div className="grid grid-cols-2 sm:grid-cols-3 gap-3">
                {gachaList.map(g => (
                  <div key={g.id} className="bg-stone-900 border border-stone-800 p-3 rounded-xl flex items-center justify-between">
                    <div className="flex items-center gap-2 truncate">
                      <span className="text-2xl">{g.emoji}</span>
                      <span className="text-sm text-stone-200 truncate font-bold">{g.name}</span>
                    </div>
                    <button onClick={() => handleDeleteGacha(g.id)} className="text-stone-500 hover:text-rose-400 p-1"><Trash2 className="w-4 h-4" /></button>
                  </div>
                ))}
              </div>
            </div>

            {/* ★ 學生大頭貼與過關專屬圖文管理 ★ */}
            <div ref={rewardFormRef} className={`mb-10 bg-stone-950/50 border rounded-2xl p-6 transition-colors ${editingRewardId ? 'border-cyan-400' : 'border-stone-800'}`}>
              <div className="flex items-center justify-between mb-4">
                <h3 className="font-bold text-cyan-400 text-xl flex items-center gap-2 border-l-4 border-cyan-500 pl-3">
                  <Users className="w-5 h-5" />
                  {editingRewardId ? `正在修改：座號 ${editingRewardId}` : '學生大頭貼與過關專屬圖文管理'}
                </h3>
                {editingRewardId && (
                  <button type="button" onClick={resetRewardForm} className="text-sm bg-stone-800 hover:bg-stone-700 text-stone-200 px-3 py-1.5 rounded-lg flex items-center gap-1">
                    <X className="w-4 h-4" /> 取消修改
                  </button>
                )}
              </div>

              <form onSubmit={handleSaveStudentReward} className="space-y-4">
                <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
                  <div>
                    <label className="text-sm text-stone-300 mb-1 block">座號 (例如：01)</label>
                    <input type="text" placeholder="輸入座號..." value={newRewardId} onChange={e => setNewRewardId(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-cyan-500" />
                  </div>
                  <div>
                    <label className="text-sm text-stone-300 mb-1 block">左上角大頭貼網址 (URL)</label>
                    <input type="text" placeholder="貼上大頭貼圖片網址..." value={newRewardAvatar} onChange={e => setNewRewardAvatar(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-cyan-500" />
                  </div>
                  <div>
                    <label className="text-sm text-stone-300 mb-1 block">過關直式獎勵圖網址 (URL)</label>
                    <input type="text" placeholder="貼上直式獎勵圖網址..." value={newRewardImage} onChange={e => setNewRewardImage(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-cyan-500" />
                  </div>
                </div>
                <div>
                  <label className="text-sm text-stone-300 mb-1 block">給他的專屬評語 (船長的話)</label>
                  <textarea placeholder="例如：沛均表現得很好..." value={newRewardText} onChange={e => setNewRewardText(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-cyan-500" rows="2" />
                </div>
                <button type="submit" className="bg-cyan-600 hover:bg-cyan-500 text-white font-bold py-3 px-6 rounded-xl text-base">
                  {editingRewardId ? '儲存修改' : '儲存學生資料'}
                </button>
              </form>

              {studentRewards.length > 0 && (
                <div className="mt-6 border-t border-stone-800 pt-4">
                  <div className="text-sm text-stone-400 mb-3">已設定的學生清單（共 {studentRewards.length} 位）：</div>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    {studentRewards.map(r => (
                      <div key={r.id} className={`bg-stone-900 border p-3.5 rounded-xl flex items-center gap-3 ${editingRewardId === r.id ? 'border-cyan-400' : 'border-stone-700'}`}>
                        <img src={r.avatar || DEFAULT_AVATAR} alt="avatar" className="w-12 h-12 rounded-full object-cover border-2 border-amber-400 shrink-0" />
                        <div className="flex-1 min-w-0">
                          <div className="text-amber-400 font-black text-base">座號: {r.id}</div>
                          <div className="text-stone-300 text-sm truncate">{r.text}</div>
                        </div>
                        <div className="flex items-center gap-1 shrink-0">
                          <button type="button" onClick={() => handleStartEditReward(r)} className="text-cyan-400 hover:text-cyan-300 p-2 bg-stone-800 rounded-lg" title="修改"><Pencil className="w-4 h-4" /></button>
                          <button type="button" onClick={() => handleDeleteReward(r.id)} className="text-stone-500 hover:text-rose-400 p-2 bg-stone-800 rounded-lg" title="刪除"><Trash2 className="w-4 h-4" /></button>
                        </div>
                      </div>
                    ))}
                  </div>
                </div>
              )}
            </div>

            {/* ★ 新增 / 修改地圖島嶼關卡 (支援 4 種題型) ★ */}
            <div ref={questionFormRef} className="mb-10">
              <div className="flex items-center justify-between mb-4">
                <h3 className="font-bold text-amber-400 text-xl flex items-center gap-2 border-l-4 border-amber-500 pl-3">
                  <Edit3 className="w-5 h-5" />
                  {editingQuestionId ? `正在修改關卡：${newTitle}` : '新增地圖島嶼 (評量關卡)'}
                </h3>
                {editingQuestionId && (
                  <button type="button" onClick={resetQuestionForm} className="text-sm bg-stone-800 hover:bg-stone-700 text-stone-200 px-3 py-1.5 rounded-lg flex items-center gap-1">
                    <X className="w-4 h-4" /> 取消修改
                  </button>
                )}
              </div>

              <form onSubmit={handleSaveQuestion} className={`bg-stone-950/50 border rounded-2xl p-6 space-y-4 ${editingQuestionId ? 'border-amber-400' : 'border-stone-800'}`}>
                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <input type="text" placeholder="關卡名稱 (例：第7關...)" value={newTitle} onChange={e => setNewTitle(e.target.value)} className="bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" />
                  <input type="text" placeholder="領域標籤 (例：自然科學)" value={newTag} onChange={e => setNewTag(e.target.value)} className="bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" />
                </div>
                <input type="text" placeholder="島嶼背景圖片網址 (URL)" value={newImage} onChange={e => setNewImage(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" />
                <textarea placeholder="題目描述..." value={newDesc} onChange={e => setNewDesc(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" rows="2" />

                <div className="flex flex-wrap items-center gap-4 bg-stone-900 p-4 rounded-xl border border-stone-700">
                  <span className="text-stone-300 text-base font-bold">題型設定：</span>
                  {[
                    { id: 'multiple-choice', label: '選擇題' },
                    { id: 'fill-in', label: '填充題' },
                    { id: 'ordering', label: '排列組合' },
                    { id: 'matching', label: '連連看' }
                  ].map(t => (
                    <label key={t.id} className="flex items-center gap-2 text-base text-stone-100 cursor-pointer font-bold">
                      <input type="radio" checked={qType === t.id} onChange={() => setQType(t.id)} className="accent-amber-500 w-4 h-4" /> {t.label}
                    </label>
                  ))}
                </div>

                {qType === 'multiple-choice' && (
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 bg-stone-900/50 p-4 rounded-xl border border-stone-800">
                    {newOptions.map((opt, i) => <input key={i} type="text" placeholder={`選項 ${String.fromCharCode(65 + i)}`} value={opt} onChange={e => { const up = [...newOptions]; up[i] = e.target.value; setNewOptions(up); }} className="bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" />)}
                    <div className="col-span-1 sm:col-span-2 flex items-center justify-end mt-2 gap-3">
                      <span className="text-base font-bold text-stone-300">正確解答：</span>
                      <select value={newMCQAnswer} onChange={e => setNewMCQAnswer(e.target.value)} className="bg-stone-900 border border-stone-700 rounded-xl p-2.5 text-stone-100 text-base font-bold outline-none">
                        <option value={0}>選項 A</option><option value={1}>選項 B</option><option value={2}>選項 C</option><option value={3}>選項 D</option>
                      </select>
                    </div>
                  </div>
                )}

                {qType === 'fill-in' && (
                  <div className="bg-stone-900/50 p-4 rounded-xl border border-stone-800">
                    <input type="text" placeholder="請輸入正確的填充題文字解答" value={newFillAnswer} onChange={e => setNewFillAnswer(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500 font-bold" />
                  </div>
                )}

                {qType === 'ordering' && (
                  <div className="bg-stone-900/50 p-4 rounded-xl border border-stone-800 space-y-2">
                    <label className="text-sm text-amber-300 font-bold block">請依「正確順序」輸入項目（每行一個，系統出題時會自動打亂）：</label>
                    <textarea rows="4" placeholder={"第一項\n第二項\n第三項\n第四項"} value={newOrderText} onChange={e => setNewOrderText(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" />
                  </div>
                )}

                {qType === 'matching' && (
                  <div className="bg-stone-900/50 p-4 rounded-xl border border-stone-800 space-y-3">
                    <div className="text-sm text-amber-300 font-bold">請輸入正確的配對組合（填寫 2～4 組，空白列會自動忽略）：</div>
                    {newMatchPairs.map((pair, idx) => (
                      <div key={idx} className="grid grid-cols-2 gap-3">
                        <input type="text" placeholder={`左邊第 ${idx + 1} 項`} value={pair.left} onChange={e => { const up = [...newMatchPairs]; up[idx] = { ...up[idx], left: e.target.value }; setNewMatchPairs(up); }} className="bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" />
                        <input type="text" placeholder={`右邊配對第 ${idx + 1} 項`} value={pair.right} onChange={e => { const up = [...newMatchPairs]; up[idx] = { ...up[idx], right: e.target.value }; setNewMatchPairs(up); }} className="bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" />
                      </div>
                    ))}
                  </div>
                )}

                <div className="grid grid-cols-1 sm:grid-cols-2 gap-4 border-t border-stone-800 pt-4">
                  <div><label className="text-sm text-stone-300 mb-1 block">答對獲得金幣</label><input type="number" value={newCoin} onChange={e => setNewCoin(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" /></div>
                  <div><label className="text-sm text-stone-300 mb-1 block">過關稱讚話語</label><input type="text" placeholder="例：太棒了！" value={newSuccMsg} onChange={e => setNewSuccMsg(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" /></div>
                  <div className="sm:col-span-2"><label className="text-sm text-stone-300 mb-1 block">過關獎勵圖片 (URL)</label><input type="text" placeholder="貼上圖片網址" value={newSuccImg} onChange={e => setNewSuccImg(e.target.value)} className="w-full bg-stone-900 border border-stone-700 rounded-xl p-3 text-stone-100 text-base outline-none focus:border-amber-500" /></div>
                </div>
                <button type="submit" className="w-full bg-amber-600 hover:bg-amber-500 text-stone-50 font-black py-4 rounded-xl text-lg">
                  {editingQuestionId ? '儲存關卡修改' : '儲存並新增關卡'}
                </button>
              </form>
            </div>

            {/* 現有題庫清單 */}
            <div>
              <h3 className="font-bold text-stone-200 text-xl flex items-center gap-2 mb-4 border-l-4 border-stone-500 pl-3">地圖島嶼清單 (共 {questions.length} 關)</h3>
              <div className="grid grid-cols-1 sm:grid-cols-2 gap-3 max-h-80 overflow-y-auto pr-1">
                {questions.map((q) => (
                  <div key={q.id} className={`bg-stone-950 border p-3.5 rounded-xl flex items-center justify-between gap-3 ${editingQuestionId === q.id ? 'border-amber-400' : 'border-stone-800'}`}>
                    <div className="flex items-center gap-3 min-w-0">
                      <div className="w-12 h-12 rounded-lg bg-cover bg-center shrink-0" style={{ backgroundImage: `url('${q.image}')` }}></div>
                      <div className="min-w-0">
                        <div className="text-base font-bold text-stone-100 truncate">{q.title}</div>
                        <div className="text-sm text-amber-500 font-bold">
                          {q.coinReward} 金幣 · {q.type === 'fill-in' ? '填充' : q.type === 'ordering' ? '排列組合' : q.type === 'matching' ? '連連看' : '選擇'}
                        </div>
                      </div>
                    </div>
                    <div className="flex items-center gap-1.5 shrink-0">
                      <button type="button" onClick={() => handleStartEditQuestion(q)} className="text-amber-400 hover:text-amber-300 p-2 bg-stone-900 rounded-lg" title="修改"><Pencil className="w-4 h-4" /></button>
                      <button type="button" onClick={() => handleDeleteQ(q.id)} className="text-stone-500 hover:text-rose-400 p-2 bg-stone-900 rounded-lg" title="刪除"><Trash2 className="w-4 h-4" /></button>
                    </div>
                  </div>
                ))}
              </div>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
