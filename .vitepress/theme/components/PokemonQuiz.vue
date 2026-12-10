<script setup>
import { computed, onMounted, ref } from 'vue'
import { withBase } from 'vitepress'

const names = [
  '妙蛙种子 妙蛙草 妙蛙花 小火龙 火恐龙 喷火龙 杰尼龟 卡咪龟 水箭龟 绿毛虫',
  '铁甲蛹 巴大蝶 独角虫 铁壳蛹 大针蜂 波波 比比鸟 大比鸟 小拉达 拉达',
  '烈雀 大嘴雀 阿柏蛇 阿柏怪 皮卡丘 雷丘 穿山鼠 穿山王 尼多兰 尼多娜',
  '尼多后 尼多朗 尼多力诺 尼多王 皮皮 皮可西 六尾 九尾 胖丁 胖可丁',
  '超音蝠 大嘴蝠 走路草 臭臭花 霸王花 派拉斯 派拉斯特 毛球 摩鲁蛾 地鼠',
  '三地鼠 喵喵 猫老大 可达鸭 哥达鸭 猴怪 火暴猴 卡蒂狗 风速狗 蚊香蝌蚪',
  '蚊香君 蚊香泳士 凯西 勇基拉 胡地 腕力 豪力 怪力 喇叭芽 口呆花',
  '大食花 玛瑙水母 毒刺水母 小拳石 隆隆石 隆隆岩 小火马 烈焰马 呆呆兽 呆壳兽',
  '小磁怪 三合一磁怪 大葱鸭 嘟嘟 嘟嘟利 小海狮 白海狮 臭泥 臭臭泥 大舌贝',
  '刺甲贝 鬼斯 鬼斯通 耿鬼 大岩蛇 催眠貘 引梦貘人 大钳蟹 巨钳蟹 霹雳电球',
  '顽皮雷弹 蛋蛋 椰蛋树 卡拉卡拉 嘎啦嘎啦 飞腿郎 快拳郎 大舌头 瓦斯弹 双弹瓦斯',
  '独角犀牛 钻角犀兽 吉利蛋 蔓藤怪 袋兽 墨海马 海刺龙 角金鱼 金鱼王 海星星',
  '宝石海星 魔墙人偶 飞天螳螂 迷唇姐 电击兽 鸭嘴火兽 凯罗斯 肯泰罗 鲤鱼王 暴鲤龙',
  '拉普拉斯 百变怪 伊布 水伊布 雷伊布 火伊布 多边兽 菊石兽 多刺菊石兽 化石盔',
  '镰刀盔 化石翼龙 卡比兽 急冻鸟 闪电鸟 火焰鸟 迷你龙 哈克龙 快龙 超梦 梦幻',
].join(' ').split(' ')

const aliases = { 18: ['比雕'], 61: ['蚊香蛙'], 62: ['快泳蛙'], 80: ['呆河马'], 122: ['吸盘魔偶'], 131: ['乘龙'] }
const id = ref(0)
const round = ref(0)
const answer = ref('')
const result = ref('')
const imageReady = ref(false)
const imageFailed = ref(false)
const choices = ref([])

const name = computed(() => names[id.value - 1])
const dexNumber = computed(() => String(id.value).padStart(3, '0'))
const revealed = computed(() => result.value === 'correct' || result.value === 'revealed')
const imageUrl = computed(() => withBase(`/pokemon/${id.value}.png`))

function shuffle(items) {
  const shuffled = [...items]
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    const item = shuffled[i]
    shuffled[i] = shuffled[j]
    shuffled[j] = item
  }
  return shuffled
}

function nextRound() {
  const candidate = 1 + Math.floor(Math.random() * (names.length - Number(id.value !== 0)))
  id.value = id.value !== 0 && candidate >= id.value ? candidate + 1 : candidate
  const correctAnswer = names[id.value - 1]
  const distractors = shuffle(names.filter((pokemon) => pokemon !== correctAnswer)).slice(0, 7)
  choices.value = shuffle([correctAnswer, ...distractors])
  round.value++
  answer.value = ''
  result.value = ''
  imageReady.value = false
  imageFailed.value = false
}

function checkAnswer() {
  const guess = answer.value.trim()
  if (!guess || !imageReady.value || revealed.value) return
  result.value = [name.value, ...(aliases[id.value] ?? [])].includes(guess) ? 'correct' : 'incorrect'
}

function chooseAnswer(choice) {
  answer.value = choice
  checkAnswer()
}

onMounted(nextRound)
</script>

<template>
  <main class="quiz" aria-labelledby="quiz-title">
    <header class="quiz-header">
      <div>
        <p class="eyebrow"><span></span> KANTO / 001–151</p>
        <h1 id="quiz-title">猜宝可梦</h1>
      </div>
      <span class="round">第 {{ round || '—' }} 题</span>
    </header>

    <div class="stage">
      <img
        v-if="id && !imageFailed"
        :key="id"
        :src="imageUrl"
        :alt="revealed ? name : '待猜的宝可梦剪影'"
        :class="{ silhouette: !revealed, ready: imageReady }"
        @load="imageReady = true"
        @error="imageFailed = true"
      >
      <p v-if="!imageReady" class="stage-status" role="status">{{ imageFailed ? '图片加载失败，请换一题。' : '正在加载剪影…' }}</p>
    </div>

    <form class="reply" @submit.prevent="checkAnswer">
      <label for="pokemon-answer">宝可梦名称</label>
      <div class="answer-row">
        <input
          id="pokemon-answer"
          v-model="answer"
          placeholder="输入中文名称"
          autocomplete="off"
          :readonly="revealed"
          @input="result === 'incorrect' && (result = '')"
        >
        <button class="primary" type="submit" :disabled="!answer.trim() || !imageReady || revealed">提交</button>
      </div>
      <details class="choices-panel">
        <summary>或选择一个答案（8 个选项）</summary>
        <div class="choices" role="group" aria-label="八个选项">
          <button
            v-for="choice in choices"
            :key="choice"
            type="button"
            class="choice secondary"
            :disabled="!imageReady || revealed"
            @click="chooseAnswer(choice)"
          >{{ choice }}</button>
        </div>
      </details>
      <div class="feedback" role="status">
        <template v-if="revealed">
          <strong>{{ result === 'correct' ? '答对了！' : '答案：' }}{{ name }}</strong>
          <span class="dex-number">#{{ dexNumber }}</span>
        </template>
        <span v-else-if="result === 'incorrect'" class="incorrect">没猜中，再试一次。</span>
      </div>
      <div class="actions">
        <button type="button" class="secondary" :disabled="!id || revealed" @click="result = 'revealed'">显示答案</button>
        <button type="button" :class="revealed || imageFailed ? 'primary' : 'secondary'" :disabled="!id" @click="nextRound()">下一题 <span aria-hidden="true">→</span></button>
      </div>
    </form>
  </main>
</template>

<style scoped>
.quiz {
  --paper: #fbfcf8;
  --ink: #1b2620;
  --muted: #4a6054;
  --edge: #c5d0c8;
  --accent: #d6ef8d;
  --stage: #edf3ee;
  width: min(100% - 32px, 640px);
  margin: 32px auto 48px;
  color: var(--ink);
  font-family: 'Noto Sans SC', 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.dark .quiz {
  --paper: #202823;
  --ink: #f1f5ee;
  --muted: #becfc3;
  --edge: #526459;
}

.quiz-header { display: flex; justify-content: space-between; align-items: end; gap: 12px; margin-bottom: 16px; }
.eyebrow { display: flex; align-items: center; gap: 8px; margin: 0 0 8px; color: var(--muted); font: 700 12px/1.5 ui-monospace, monospace; }
.eyebrow span { width: 9px; height: 9px; border-radius: 50%; background: #4b8567; }
.quiz h1 { margin: 0; font-size: 38px; line-height: 1.15; font-weight: 850; letter-spacing: 0; }
.round, .dex-number { color: var(--muted); font-size: 13px; font-variant-numeric: tabular-nums; white-space: nowrap; }
.stage {
  display: grid;
  grid-template: minmax(0, 1fr) / minmax(0, 1fr);
  place-items: center;
  min-height: 220px;
  height: min(49vw, 320px);
  overflow: hidden;
  border: 1px solid #c5d0c8;
  border-radius: 8px;
  color: #354a40;
  background-color: var(--stage);
  background-image: radial-gradient(circle, #bdcdc2 1px, transparent 1px);
  background-size: 18px 18px;
}
.stage img, .stage-status { grid-area: 1 / 1; }
.stage img { display: block; width: min(78%, 280px); height: 88%; min-height: 0; object-fit: contain; visibility: hidden; }
.stage img.ready { visibility: visible; }
.stage img.silhouette { filter: brightness(0); }
.stage-status { margin: 0; padding: 12px; text-align: center; }
.reply { margin-top: 20px; }
.reply label { display: block; margin-bottom: 6px; font-size: 14px; font-weight: 700; }
.answer-row { display: grid; grid-template-columns: minmax(0, 1fr) 76px; gap: 8px; }
.reply input, .reply button { min-height: 44px; border: 1px solid var(--edge); border-radius: 6px; }
.reply input { width: 100%; padding: 0 12px; color: var(--ink); background: var(--paper); font-size: 16px; }
.reply input::placeholder { color: var(--muted); }
.reply :focus-visible { outline: 2px solid #53a477; outline-offset: 2px; }
.choices-panel { margin-top: 12px; }
.choices-panel summary { padding: 10px 12px; border: 1px solid var(--edge); border-radius: 6px; color: var(--ink); background: var(--paper); font-size: 14px; cursor: pointer; }
.choices-panel[open] summary { margin-bottom: 8px; }
.choices { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }
.reply .choice { width: 100%; }
.feedback { display: flex; align-items: center; gap: 10px; min-height: 42px; }
.incorrect { color: #a63d27; }
.dark .incorrect { color: #ffaf9e; }
.actions { display: flex; justify-content: space-between; gap: 8px; }
.reply button { padding: 0 12px; font-size: 14px; font-weight: 700; cursor: pointer; }
.reply button:disabled { opacity: .5; cursor: default; }
.primary { color: #202b17; background: var(--accent); }
.secondary { color: var(--ink); background: var(--paper); }
.reply button:not(:disabled):hover { border-color: #53a477; }

@media (max-width: 420px) {
  .quiz { margin-top: 24px; }
  .quiz h1 { font-size: 30px; }
}
</style>