<template>
  <div class="scannar-container">
    <header class="hero-header">
      <div class="badge">🎓 食育科普點餐教具</div>
      <h1>🧋 糖分特工隊</h1>
      <p>手搖飲熱量大魔王解密！一秒測出你的珍奶等於幾碗白飯</p>
    </header>

    <section class="knowledge-section">
      <h2 class="section-title">💡 避坑指南：點餐前的 3 個健康冷知識</h2>
      <div class="knowledge-grid">
        <div 
          v-for="(tip, index) in knowledgeTips" 
          :key="index" 
          class="knowledge-card"
          :class="{ expanded: tip.isOpen }"
          @click="tip.isOpen = !tip.isOpen"
        >
          <div class="card-header">
            <span class="tip-icon">{{ tip.icon }}</span>
            <h3>{{ tip.title }}</h3>
            <span class="toggle-arrow">{{ tip.isOpen ? '▲' : '▼' }}</span>
          </div>
          <p v-if="tip.isOpen" class="card-content">
            {{ tip.content }}
          </p>
          <small v-else class="click-hint">點擊解密科普知識...</small>
        </div>
      </div>
    </section>

    <div class="main-layout">
      <section class="control-panel">
        <h2 class="section-title">✨ 點餐模擬器</h2>
        
        <div class="form-group">
          <label>1. 選擇容量</label>
          <div class="radio-group">
            <button 
              v-for="(val, key) in sizeOptions" 
              :key="key"
              :class="{ active: selectedSize === key }"
              @click="selectedSize = key"
            >
              {{ key }} ({{ val }}ml)
            </button>
          </div>
        </div>

        <div class="form-group">
          <label>2. 選擇茶底 <span class="edu-tag">教學：注意基底是否含奶精</span></label>
          <div class="select-wrapper">
            <select v-model="selectedBase" class="styled-select">
              <option v-for="base in drinkBases" :key="base.name" :value="base">
                {{ base.name }} (約 {{ base.calories }} kcal)
              </option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <label>3. 選擇甜度 (折算方糖數)</label>
          <div class="radio-group">
            <button 
              v-for="sugar in sugarLevels" 
              :key="sugar.name"
              :class="{ active: selectedSugar.name === sugar.name }"
              @click="selectedSugar = sugar"
            >
              {{ sugar.name }}
            </button>
          </div>
          <div class="sugar-wall" v-if="selectedSugar.cubes > 0">
            <span class="sugar-wall-title">實體化糖量震撼：</span>
            <div class="cubes-container">
              <span v-for="n in selectedSugar.cubes" :key="n" class="cube-emoji">🍬</span>
            </div>
          </div>
        </div>

        <div class="form-group">
          <label>4. 邪惡配料特區 (可多選) <span class="edu-tag red">教學：透明配料通常熱量較低</span></label>
          <div class="checkbox-grid">
            <div 
              v-for="topping in toppingsList" 
              :key="topping.name"
              class="checkbox-card"
              :class="{ checked: hasTopping(topping.name) }"
              @click="toggleTopping(topping)"
            >
              <span class="emoji">{{ topping.emoji }}</span>
              <span class="name">{{ topping.name }}</span>
              <span class="cal">+{{ topping.calories }} kcal</span>
            </div>
          </div>
        </div>
      </section>

      <section class="dashboard-panel">
        <h2 class="section-title">📊 飲品熱量透視鏡</h2>
        
        <div class="cup-container">
          <div class="cup-preview" :class="{ 'danger-shake': totalCalories > 500 }">
            <div 
              class="cup-liquid" 
              :style="{ height: liquidHeight }"
              :class="{ 'has-pearls': hasTopping('波霸珍珠') }"
            >
              <div class="current-drink-name">
                {{ selectedSize }} · {{ selectedBase.name }}<br>
                <small>{{ selectedSugar.name }} / {{ toppingNamesSummary }}</small>
              </div>
            </div>
          </div>
          <div class="cup-shadow"></div>
        </div>

        <div class="results-box">
          <div class="result-item text-glow-cal">
            <span class="label">總估計熱量</span>
            <span class="value total-cal">{{ totalCalories }} <small>kcal</small></span>
            <span class="edu-percentage">佔每日建議熱量 <b>{{ caloriePercentage }}%</b></span>
          </div>
          <div class="result-item text-glow-sugar">
            <span class="label">估計含糖量</span>
            <span class="value total-sugar">🍬 × {{ totalSugarCubes }} 顆</span>
            <span class="edu-percentage" :class="{ 'over-limit': totalSugarCubes > 5 }">
              {{ totalSugarCubes > 5 ? '❌ 已超標' : '✅ 未超標' }} (上限5顆)
            </span>
          </div>
        </div>

        <div class="verdict-card" :class="verdictClass">
          <h3>⚖️ 特工健康報告書</h3>
          <p class="rice-calc">
            📊 換算熱量：這杯飲料相當於吃下了 <strong>{{ equivalentRice }}</strong> 碗白飯。
          </p>
          <p class="burn-calc">
            🏃‍♂️ 代謝成本：你需要慢跑 <strong>{{ heavyExerciseTime }}</strong> 分鐘才能完全消耗。
          </p>
          
          <div class="dynamic-edu-tips" v-if="eduAdviceText">
            <div class="edu-advice-title">💡 點餐成分科普：</div>
            <p class="edu-advice-content">{{ eduAdviceText }}</p>
          </div>
          
          <div v-if="totalCalories >= 500" class="warning-text">
            🚨 警報！這杯是熱量炸彈！配料或甜度太高囉，建議改成微糖或去掉一種配料！
          </div>
          <div v-else-if="totalCalories >= 250" class="warning-text">
            ⚠️ 輕鬆一下還行，但要注意下一餐的澱粉與油脂攝取量喔！
          </div>
          <div v-else class="warning-text">
            ✅ 完美！這是一杯非常優秀的低負擔輕手搖！
          </div>
        </div>
      </section>
    </div>

    <hr class="section-divider" />
    
    <section class="quiz-section">
      <h2 class="section-title">✍️ 終極特工隨堂測驗</h2>
      <p class="quiz-subtitle">學完科普點餐法，快來測試你的「抗糖戰鬥力」有沒有滿分吧！</p>
      
      <div class="quiz-grid">
        <div 
          v-for="(quiz, qIdx) in quizList" 
          :key="qIdx" 
          class="quiz-card"
          :class="{ 'is-answered': quiz.selectedAnswer !== null }"
        >
          <div class="quiz-header">
            <span class="quiz-number">Q{{ qIdx + 1 }}</span>
            <span class="quiz-tag">{{ quiz.tag }}</span>
          </div>
          <h3 class="quiz-question">{{ quiz.question }}</h3>
          
          <div class="quiz-options">
            <button
              v-for="(option, oIdx) in quiz.options"
              :key="oIdx"
              class="option-btn"
              :class="{
                'active': quiz.selectedAnswer === oIdx,
                'correct': quiz.selectedAnswer !== null && oIdx === quiz.correctAnswer,
                'wrong': quiz.selectedAnswer === oIdx && oIdx !== quiz.correctAnswer
              }"
              :disabled="quiz.selectedAnswer !== null"
              @click="quiz.selectedAnswer = oIdx"
            >
              <span class="option-label">{{ ['A', 'B', 'C', 'D'][oIdx] }}</span>
              {{ option }}
            </button>
          </div>

          <div v-if="quiz.selectedAnswer !== null" class="quiz-feedback" :class="quiz.selectedAnswer === quiz.correctAnswer ? 'success' : 'error'">
            <div class="feedback-title">
              {{ quiz.selectedAnswer === quiz.correctAnswer ? '🎉 答對了！太厲害了！' : '❌ 哎呀，答錯囉！' }}
            </div>
            <p class="feedback-explain"><b>關鍵解析：</b>{{ quiz.explanation }}</p>
          </div>
        </div>
      </div>

      <div v-if="isAllAnswered" class="quiz-score-board">
        <div class="score-emoji">🏆</div>
        <div class="score-info">
          <h3>特工考核結算：獲得 <span>{{ totalScore }}</span> 分！</h3>
          <p>{{ scoreComment }}</p>
        </div>
        <button class="reset-quiz-btn" @click="resetQuiz">重新挑戰</button>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'

// --- 冷知識庫資料 (教學導向) ---
const knowledgeTips = reactive([
  {
    icon: '💣',
    title: '「微糖」其實不微量？',
    content: '一般飲料店的「微糖（3分糖）」通常指的是額外添加的蔗糖量，但如果茶底本身有加鮮奶或水果原汁，加上配料本身的蜜糖，整杯的總含糖量往往會逼近半糖甚至全糖！',
    isOpen: false
  },
  {
    icon: '☠️',
    title: '隱形熱量大魔王：奶蓋與椰果',
    content: '大家都知道珍珠熱量高，但其實「奶蓋」是由鮮奶油與起司粉打發而成，油脂含量極高，大杯加滿奶蓋直接飆破 200 大卡！而「椰果」雖然聽起來健康，但製作過程中會浸泡大量高濃度糖漿，熱量甚至超越布丁！',
    isOpen: false
  },
  {
    icon: '🌾',
    title: '想咬東西？選這些配料負擔最少',
    content: '如果嘴饞想滿足咀嚼肌，建議捨棄珍珠、芋圓等澱粉類配料，改選「寒天晶球、愛玉、仙草或蘆薈」。這些配料本身熱量極低（每份約 30-50 大卡），是減脂期的無痛救星！',
    isOpen: false
  }
])

// --- 選項資料集 ---
const sizeOptions = { '大杯': 700, '中杯': 500 }

const drinkBases = [
  { name: '四季春青茶/紅茶 (無奶)', calories: 0 },
  { name: '經典奶茶 (奶精)', calories: 250 },
  { name: '鮮奶拿鐵 (鮮奶)', calories: 150 },
  { name: '黑糖鮮奶', calories: 320 }
]

const sugarLevels = [
  { name: '無糖 (0分糖)', cubes: 0, calories: 0 },
  { name: '微糖 (3分糖)', cubes: 3, calories: 60 },
  { name: '半糖 (5分糖)', cubes: 5, calories: 100 },
  { name: '全糖 (10分糖)', cubes: 10, calories: 200 }
]

const toppingsList = [
  { name: '波霸珍珠', calories: 220, emoji: '⚫' },
  { name: '布丁 (一顆)', calories: 110, emoji: '🍮' },
  { name: '椰果', calories: 140, emoji: '🥥' },
  { name: '奶蓋', calories: 200, emoji: '☁️' },
  { name: '蘆薈/寒天', calories: 40, emoji: '💎' }
]

// --- 狀態綁定 ---
const selectedSize = ref('大杯')
const selectedBase = ref(drinkBases[0])
const selectedSugar = ref(sugarLevels[1]) 
const selectedToppings = ref([])

// --- 互動方法 ---
const toggleTopping = (topping) => {
  const index = selectedToppings.value.findIndex(t => t.name === topping.name)
  if (index === -1) {
    selectedToppings.value.push(topping)
  } else {
    selectedToppings.value.splice(index, 1)
  }
}

const hasTopping = (name) => selectedToppings.value.some(t => t.name === name)

// --- 計算屬性 (融入健康教學計算) ---
const totalCalories = computed(() => {
  let baseCal = selectedBase.value.calories
  let sugarCal = selectedSugar.value.calories
  let toppingCal = selectedToppings.value.reduce((sum, t) => sum + t.calories, 0)
  let multiplier = selectedSize.value === '中杯' ? 0.8 : 1
  return Math.round((baseCal + sugarCal) * multiplier + toppingCal)
})

const totalSugarCubes = computed(() => selectedSugar.value.cubes)
const equivalentRice = computed(() => (totalCalories.value / 280).toFixed(1))
const heavyExerciseTime = computed(() => Math.round(totalCalories.value / 8))

// 計算佔每日 2000 大卡熱量的百分比
const caloriePercentage = computed(() => ((totalCalories.value / 2000) * 100).toFixed(0))

const toppingNamesSummary = computed(() => {
  if (selectedToppings.value.length === 0) return '不加料'
  return selectedToppings.value.map(t => t.name).join('+')
})

const verdictClass = computed(() => {
  if (totalCalories.value >= 500) return 'danger'
  if (totalCalories.value >= 250) return 'warning'
  return 'safe'
})

const liquidHeight = computed(() => {
  let baseHeight = selectedSize.value === '中杯' ? 65 : 75
  let toppingBonus = selectedToppings.value.length * 6
  return `${Math.min(baseHeight + toppingBonus, 95)}%`
})

// --- 動態衛教評語邏輯 (教學核心) ---
const eduAdviceText = computed(() => {
  let advices = []
  if (selectedBase.value.name.includes('奶精')) {
    advices.push('【奶精警告】奶精並非牛奶，主成分為植物油與糊精，飽和脂肪較高，多喝容易增加心血管負擔。')
  }
  if (selectedBase.value.name.includes('黑糖鮮奶')) {
    advices.push('【黑糖陷阱】黑糖雖然聽起來天然，但含糖量極高，這類茶底通常無法調整甜度，容易在不知不覺中攝取過多糖分。')
  }
  if (hasTopping('奶蓋')) {
    advices.push('【奶蓋知識】奶蓋是由鮮奶油、煉乳與起司打發而成，屬於「純油脂類」配料，是造成體脂肪囤積的隱形殺手。')
  }
  if (hasTopping('波霸珍珠') && selectedSugar.value.cubes >= 5) {
    advices.push('【雙重糖分】珍珠在製程中會使用大量蜜糖熬煮，若同時搭配半糖以上飲料，整杯含糖量將嚴重超標。')
  }
  return advices.length > 0 ? advices.join(' ') : '目前搭配組合配置優良，繼續保持健康的飲水點餐習慣！'
})

// --- 新增：隨堂測驗資料集與邏輯 ---
const quizList = reactive([
  {
    tag: '糖分觀念',
    question: '當你點了微糖（3分糖）的水果茶，這杯飲料的總含糖量通常會如何？',
    options: [
      '只有原本全糖的 30%，非常安全',
      '可能接近半糖甚至全糖，因為水果原汁與配料自帶蜜糖',
      '完全沒有任何糖分，純屬心理安慰',
      '比點全糖還要甜'
    ],
    correctAnswer: 1,
    selectedAnswer: null,
    explanation: '水果茶通常會加入果醬、濃縮汁或新鮮水果，這些成分本身含糖量極高，再加上配料可能用糖蜜過，所以即使點微糖，總糖量還是容易爆表喔！'
  },
  {
    tag: '油脂陷阱',
    question: '小明正在實行減脂計畫，嘴饞想喝飲料，下列哪一個茶底或配料的組合脂肪量最高、最該避開？',
    options: [
      '四季春青茶 + 蘆薈',
      '鮮奶拿鐵 + 寒天晶球',
      '黑糖鮮奶 + 波霸珍珠',
      '經典奶茶 + 厚厚一層奶蓋'
    ],
    correctAnswer: 3,
    selectedAnswer: null,
    explanation: '經典奶茶的奶精主成分是植物油，而奶蓋更是由鮮奶油與起司粉打發而成，兩者都是純油脂大魔王，加在一起直接讓體脂肪飆升！'
  },
  {
    tag: '無痛減脂',
    question: '如果今天下午茶真的很想享受「有東西咬」的咀嚼感，選哪一組配料對身體負擔最小？',
    options: [
      '波霸珍珠 + 布丁',
      '寒天晶球 + 仙草凍',
      '椰果 + 芋圓',
      '奶蓋 + 雙倍珍珠'
    ],
    correctAnswer: 1,
    selectedAnswer: null,
    explanation: '寒天與仙草、愛玉等配料水分含量高、本身熱量極低（每份約 30-50 大卡）。而珍珠、芋圓屬於澱粉類，椰果則吸飽了高濃度糖漿，熱量都高出許多。'
  }
])

// 是否全部作答完畢
const isAllAnswered = computed(() => quizList.every(q => q.selectedAnswer !== null))

// 計算總分
const totalScore = computed(() => {
  let correctCount = quizList.filter(q => q.selectedAnswer === q.correctAnswer).length
  if (correctCount === 0) return 0
  if (correctCount === 1) return 33
  if (correctCount === 2) return 66
  return 100
})

// 根據分數給予評語
const scoreComment = computed(() => {
  if (totalScore.value === 100) return '太完美了！你已經掌握了手搖飲點餐的精髓，是高能的健康控糖特工！'
  if (totalScore.value >= 60) return '表現不錯！對隱形熱量有基本概念，點餐前記得多複習一下避坑指南唷！'
  return '特工警報！你很容易掉入手搖飲的糖分陷阱中，快重新對照左側的科普標籤多玩幾次模擬器吧！'
})

// 重設測驗
const resetQuiz = () => {
  quizList.forEach(q => q.selectedAnswer = null)
}
</script>

<style scoped>
/* ==========================================================================
   1. 基礎結構與高質感層次 (延續高層次美學)
   ========================================================================== */
.scannar-container {
  max-width: 1100px;
  margin: 40px auto;
  padding: 35px;
  font-family: 'PingFang TC', 'SF Pro Display', sans-serif;
  background: #fdfbf7; 
  border-radius: 32px;
  box-shadow: 0 4px 20px rgba(139, 94, 60, 0.05), 0 20px 50px rgba(139, 94, 60, 0.12);
  color: #3d2d20;
}

.hero-header {
  text-align: center;
  margin-bottom: 40px;
  padding: 30px;
  background: linear-gradient(135deg, #ffffff 0%, #fff9f2 100%);
  border-radius: 24px;
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 10px 25px rgba(139, 94, 60, 0.03);
}
.badge {
  display: inline-block;
  background: linear-gradient(135deg, #ff7b7b 0%, #ff5252 100%);
  color: white;
  padding: 5px 16px;
  border-radius: 50px;
  font-weight: 700;
  font-size: 13px;
  margin-bottom: 12px;
}
.hero-header h1 {
  font-size: 38px;
  font-weight: 900;
  color: #ff9429;
}

/* 知識區 */
.knowledge-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
}
@media (max-width: 850px) { .knowledge-grid { grid-template-columns: 1fr; } }
.knowledge-card {
  background: #ffffff;
  border: 1px solid #ede4dc;
  border-radius: 20px;
  padding: 18px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
}
.knowledge-card:hover {
  border-color: #ff9f43;
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(255, 159, 67, 0.12);
}
.knowledge-card.expanded {
  border-color: #ff9f43;
  box-shadow: 0 10px 30px rgba(255, 159, 67, 0.15);
}
.card-header { display: flex; align-items: center; gap: 10px; }
.knowledge-card h3 { margin: 0; font-size: 15px; font-weight: 700; flex-grow: 1; color: #4a3525; }
.card-content { margin: 12px 0 0 0; font-size: 13.5px; color: #635041; line-height: 1.6; border-top: 1px solid #f8f3ee; padding-top: 12px; }

/* 版面配置 */
.main-layout {
  display: grid;
  grid-template-columns: 1.25fr 1fr;
  gap: 35px;
}
@media (max-width: 850px) { .main-layout { grid-template-columns: 1fr; } }

.section-title {
  font-size: 19px;
  font-weight: 800;
  border-left: 5px solid #ff9f43;
  padding-left: 12px;
  margin-bottom: 24px;
}

/* 表單與教學標籤樣式 */
.form-group {
  background: #f7f3ee; 
  padding: 22px;
  border-radius: 20px;
  margin-bottom: 24px;
  border: 1px solid #ebe4dc;
}
.form-group label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 800;
  font-size: 14.5px;
  color: #594433;
  margin-bottom: 14px;
}

/* 教學提示專用小徽章 */
.edu-tag {
  font-size: 11.5px;
  font-weight: 700;
  color: #27ae60;
  background: #e8f8f0;
  padding: 2px 8px;
  border-radius: 6px;
}
.edu-tag.red {
  color: #e74c3c;
  background: #fdedec;
}

/* 互動按鈕 */
.radio-group { display: flex; flex-wrap: wrap; gap: 10px; }
.radio-group button {
  flex: 1;
  padding: 13px 10px;
  border: 1px solid #e1d6cc;
  background: #ffffff;
  border-radius: 14px;
  cursor: pointer;
  font-weight: 700;
  font-size: 14px;
  transition: all 0.2s;
}
.radio-group button.active {
  background: #ff9f43;
  color: white;
  border-color: #ff9f43;
  box-shadow: 0 6px 15px rgba(255, 159, 67, 0.35);
}

.styled-select {
  width: 100%;
  padding: 14px;
  border: 1px solid #e1d6cc;
  border-radius: 14px;
  font-size: 15px;
  font-weight: 600;
  background: #ffffff;
  outline: none;
}

/* 實體化方糖展示牆樣式 */
.sugar-wall {
  margin-top: 14px;
  padding: 12px;
  background: #ffffff;
  border-radius: 12px;
  border: 1px dashed #e1d6cc;
}
.sugar-wall-title {
  font-size: 12px;
  font-weight: 700;
  color: #7c6857;
  display: block;
  margin-bottom: 6px;
}
.cubes-container {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}
.cube-emoji {
  font-size: 18px;
  animation: popIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
@keyframes popIn {
  0% { transform: scale(0); }
  100% { transform: scale(1); }
}

/* 配料卡片 */
.checkbox-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
.checkbox-card {
  padding: 14px;
  border: 1px solid #e1d6cc;
  background: #ffffff;
  border-radius: 14px;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: all 0.2s ease;
}
.checkbox-card .emoji { font-size: 26px; }
.checkbox-card .name { font-weight: 700; font-size: 14px; }
.checkbox-card .cal { font-size: 12px; color: #9c897a; }
.checkbox-card.checked {
  background: #fff9f3;
  border-color: #ff9f43;
  box-shadow: 0 6px 16px rgba(255, 159, 67, 0.15);
}

/* ==========================================================================
   2. 右側數據與健康科普報告書
   ========================================================================== */
.dashboard-panel {
  background: #ffffff;
  padding: 30px;
  border-radius: 28px;
  border: 1px solid #ede5dd;
  box-shadow: 0 15px 45px rgba(139, 94, 60, 0.08);
  display: flex;
  flex-direction: column;
}

.cup-container { display: flex; flex-direction: column; align-items: center; margin-bottom: 25px; }
.cup-preview {
  height: 190px;
  background: rgba(245, 241, 237, 0.6);
  width: 125px;
  border-bottom-left-radius: 38px;
  border-bottom-right-radius: 38px;
  border: 4px solid #3d2d20;
  border-top: none;
  position: relative;
  overflow: hidden;
}
.cup-liquid {
  position: absolute;
  bottom: 0;
  width: 100%;
  background: #e9c49f; 
  display: flex;
  align-items: center;
  justify-content: center;
  transition: height 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.cup-liquid.has-pearls { background: linear-gradient(to top, #2b1b10 25%, #e9c49f 35%); }
.current-drink-name { font-size: 11px; font-weight: 800; padding: 0 10px; text-align: center; }
.cup-shadow { width: 90px; height: 10px; background: rgba(139, 94, 60, 0.2); border-radius: 50%; margin-top: -6px; filter: blur(2px); }

.danger-shake { animation: shake 0.4s infinite linear; }
@keyframes shake {
  0% { transform: rotate(0deg); }
  50% { transform: rotate(0.5deg); }
  100% { transform: rotate(0deg); }
}

/* 數據結果與換算提示 */
.results-box { display: flex; gap: 15px; margin-bottom: 24px; }
.result-item { flex: 1; background: #faf8f5; padding: 16px; border-radius: 16px; text-align: center; border: 1px solid #f0e6dd; }
.result-item .label { display: block; font-size: 12.5px; font-weight: 700; color: #8c7664; margin-bottom: 4px; }
.result-item .value { font-weight: 900; font-size: 22px; }

.text-glow-cal .total-cal { color: #ff5252; }
.text-glow-sugar .total-sugar { color: #1abc9c; }

/* 佔比與超標警告文字樣式 */
.edu-percentage {
  display: block;
  font-size: 11px;
  margin-top: 4px;
  color: #7c6857;
}
.edu-percentage b { color: #ff5252; }
.edu-percentage.over-limit {
  color: #e74c3c;
  font-weight: 700;
  animation: flash 1s infinite alternate;
}
@keyframes flash {
  0% { opacity: 0.6; }
  100% { opacity: 1; }
}

/* 評語報告卡片 */
.verdict-card { padding: 22px; border-radius: 18px; flex-grow: 1; }
.verdict-card h3 { margin-top: 0; margin-bottom: 12px; font-size: 17px; font-weight: 800; }
.rice-calc, .burn-calc { margin: 8px 0; font-size: 14.5px; font-weight: 600; }
.warning-text { margin-top: 14px; font-weight: 700; font-size: 13.5px; line-height: 1.5; padding-top: 10px; border-top: 1px dashed rgba(0,0,0,0.06); }

/* 動態衛教提示小區塊 */
.dynamic-edu-tips {
  margin: 12px 0;
  padding: 12px;
  background: rgba(255, 255, 255, 0.65);
  border-radius: 10px;
  border-left: 4px solid #ff9f43;
}
.edu-advice-title {
  font-size: 12.5px;
  font-weight: 800;
  color: #d35400;
  margin-bottom: 4px;
}
.edu-advice-content {
  font-size: 12px;
  line-height: 1.5;
  margin: 0;
  color: #514235;
}

.danger { background-color: #fff1f3; color: #c0392b; border: 1.5px solid #ffccd3; }
.warning { background-color: #fefbe7; color: #d48806; border: 1.5px solid #ffe79a; }
.safe { background-color: #f1fbe9; color: #27ae60; border: 1.5px solid #c7eed8; }

/* ==========================================================================
   3. 新增：手搖健康隨堂測驗樣式
   ========================================================================== */
.section-divider {
  border: none;
  border-top: 2px dashed #ede4dc;
  margin: 40px 0;
}

.quiz-subtitle {
  font-size: 14px;
  color: #7c6857;
  margin-top: -15px;
  margin-bottom: 25px;
}

.quiz-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.quiz-card {
  background: #ffffff;
  border: 1px solid #ede5dd;
  border-radius: 20px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 12px rgba(139, 94, 60, 0.03);
  transition: all 0.3s ease;
}

.quiz-card.is-answered {
  border-color: #e1d6cc;
  background: #faf8f5;
}

.quiz-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.quiz-number {
  font-size: 18px;
  font-weight: 900;
  color: #ff9f43;
}

.quiz-tag {
  font-size: 11px;
  font-weight: 700;
  color: #8c7664;
  background: #f0e6dd;
  padding: 2px 8px;
  border-radius: 6px;
}

.quiz-question {
  font-size: 15px;
  font-weight: 800;
  line-height: 1.5;
  color: #3d2d20;
  margin: 0 0 16px 0;
  min-height: 44px;
}

.quiz-options {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 12px;
}

.option-btn {
  text-align: left;
  padding: 11px 14px;
  font-size: 13.5px;
  font-weight: 600;
  color: #594433;
  background: #fdfbf9;
  border: 1px solid #e1d6cc;
  border-radius: 10px;
  cursor: pointer;
  display: flex;
  align-items: flex-start;
  gap: 10px;
  transition: all 0.2s ease;
}

.option-btn:hover:not(:disabled) {
  background: #fff9f2;
  border-color: #ff9f43;
}

.option-label {
  background: #f0e6dd;
  color: #7c6857;
  font-size: 11px;
  font-weight: 800;
  padding: 2px 6px;
  border-radius: 4px;
  flex-shrink: 0;
}

/* 按鈕選中、正確與錯誤狀態 */
.option-btn.active {
  border-color: #ff9f43;
  background: #fff9f2;
}

.option-btn.correct {
  background: #e8f8f0 !important;
  border-color: #27ae60 !important;
  color: #27ae60 !important;
}

.option-btn.correct .option-label {
  background: #27ae60;
  color: white;
}

.option-btn.wrong {
  background: #fdedec !important;
  border-color: #e74c3c !important;
  color: #e74c3c !important;
}

.option-btn.wrong .option-label {
  background: #e74c3c;
  color: white;
}

/* 解析反饋區 */
.quiz-feedback {
  margin-top: auto;
  padding: 12px;
  border-radius: 10px;
  font-size: 12.5px;
  line-height: 1.5;
  animation: fadeIn 0.3s ease;
}

.quiz-feedback.success {
  background: #e8f8f0;
  color: #1e7e34;
}

.quiz-feedback.error {
  background: #fdedec;
  color: #bd2130;
}

.feedback-title {
  font-weight: 800;
  margin-bottom: 4px;
}

.feedback-explain {
  margin: 0;
  color: #514235;
}

/* 分數結算看板 */
.quiz-score-board {
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, #fff9f2 0%, #f7f3ee 100%);
  border: 2px solid #ff9f43;
  padding: 25px;
  border-radius: 24px;
  gap: 20px;
  margin-top: 25px;
  box-shadow: 0 10px 25px rgba(255, 159, 67, 0.08);
  animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

@media (max-width: 600px) {
  .quiz-score-board {
    flex-direction: column;
    text-align: center;
  }
}

.score-emoji {
  font-size: 45px;
}

.score-info {
  flex-grow: 1;
}

.score-info h3 {
  margin: 0 0 6px 0;
  font-size: 18px;
  color: #3d2d20;
}

.score-info h3 span {
  color: #ff5252;
  font-size: 26px;
  font-weight: 900;
}

.score-info p {
  margin: 0;
  font-size: 14px;
  color: #635041;
  font-weight: 600;
}

.reset-quiz-btn {
  background: #ff9f43;
  color: white;
  border: none;
  padding: 12px 24px;
  font-size: 14px;
  font-weight: 700;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 4px 12px rgba(255, 159, 67, 0.3);
}

.reset-quiz-btn:hover {
  background: #e68a2e;
  transform: translateY(-2px);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(5px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>

