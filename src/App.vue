<script setup lang="ts">
import TeachingGuide from './components/TeachingGuide.vue';

const steps = [
  { title: '建立帳號', description: '完成註冊並設定基本資料。' },
  { title: '上傳頭像', description: '建議使用清晰正面照片。' },
  { title: '填寫技能', description: '列出你的主要技能與熟悉工具。' },
  { title: '完成履歷', description: '補齊工作經歷與作品集。' },
];

const tooltipSteps = [
  {
    title: '個人資料卡',
    description: '先確認基本資料與照片是否正確。',
    target: '#guide-profile',
    placement: 'bottom',
  },
  {
    title: '技能設定',
    description: '填寫核心技能，面試官更容易理解你。',
    target: '#guide-skill',
    placement: 'right',
  },
  {
    title: '預覽與送出',
    description: '確認內容後再送出，避免資訊錯誤。',
    target: '#guide-submit',
    placement: 'top',
  },
];
</script>

<template>
  <main class="page">
    <header class="page-header">
      <h1>Teaching Guide Component</h1>
      <p class="subtitle">頁面使用說明元件示範</p>
    </header>

    <TeachingGuide
      title="新手上手指南"
      description="完成以下步驟，即可開始使用完整功能。"
      :steps="steps"
      :tooltip-steps="tooltipSteps"
      cta-text="開始導覽"
    />

    <section class="demo-area">
      <div id="guide-profile" class="demo-card">
        <h3>個人資料</h3>
        <p>你的基本資料與頭像</p>
      </div>
      <div id="guide-skill" class="demo-card">
        <h3>技能設定</h3>
        <p>填寫主要技能與工具</p>
      </div>
      <div id="guide-submit" class="demo-card">
        <h3>送出設定</h3>
        <p>預覽並送出表單</p>
      </div>
    </section>
  </main>
</template>

<style scoped>
.page {
  max-width: 840px;
  margin: 0 auto;
  padding: 32px 24px 80px;
}

.page-header {
  margin-bottom: 24px;
}

.subtitle {
  color: #667085;
  margin-top: 4px;
}

.demo-area {
  margin-top: 32px;
  display: grid;
  gap: 16px;
}

.demo-card {
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 16px;
  background: #ffffff;
}

.demo-card h3 {
  margin-bottom: 4px;
}
</style>
