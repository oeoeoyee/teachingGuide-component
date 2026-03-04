# Teaching Guide Component

頁面使用說明（新手導引）元件，支援步驟清單與 Tooltip 導覽。

## Features
- 標題與描述
- 步驟清單
- Tooltip 導覽（指定 target）
- CTA 觸發導覽

## Local Development
```bash
npm install
npm run dev
```

## Usage
```vue
<script setup lang="ts">
import TeachingGuide from './components/TeachingGuide.vue';

const tooltipSteps = [
  { title: '個人資料', description: '檢查基本資料', target: '#guide-profile', placement: 'bottom' },
  { title: '技能設定', description: '填寫技能', target: '#guide-skill', placement: 'right' },
];
</script>

<template>
  <TeachingGuide
    title="新手上手指南"
    description="完成以下步驟，即可開始使用完整功能。"
    :steps="[]"
    :tooltip-steps="tooltipSteps"
    cta-text="開始導覽"
  />
</template>
```

## Component API

`TeachingGuide` Props：
- `title`：標題
- `description`：簡短說明
- `steps`：步驟陣列（title/description）
- `tooltipSteps`：Tooltip 步驟（含 `target` 與 `placement`）
- `ctaText`：CTA 按鈕文字
- `showList`：是否顯示步驟清單
- `startAt`：導覽起始步驟

Events：
- `cta-click`：點擊 CTA（若未提供 tooltipSteps）
- `start` / `finish`：導覽開始與結束

## Notes
- `tooltipSteps.target` 需對應頁面中存在的元素
