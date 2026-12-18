<template>
    <div
        class="w-full select-none font-digital-dismay px-[4px]"
        @mouseenter="hovered = true"
        @mouseleave="hovered = false"
    >
        <div class="flex justify-between text-[1vw] text-gray-600 mb-[4px]">
            <span>{{ dateStore.year }}</span>
            <span :class="hovered ? 'opacity-100' : 'opacity-0'" class="transition-all">{{ displayPercent }}%</span>
        </div>
        <div class="w-full h-[12px] bg-gray-900 rounded overflow-hidden cursor-default">
            <div class="h-full bg-orange-500 transition-all" :style="{ width: widthStyle }"></div>
        </div>
    </div>
</template>
<script setup>
const dateStore = useDateStore()
const hovered = ref(false)

const percent = computed(() => {
    const year = Number(dateStore.year)
    const start = new Date(year, 0, 1).getTime()
    const end = new Date(year + 1, 0, 1).getTime()
    // 依赖 dateStore 各字段，随每秒 tick 重新计算
    const now = new Date(
        year,
        Number(dateStore.month) - 1,
        Number(dateStore.date),
        Number(dateStore.hour),
        Number(dateStore.minute),
        Number(dateStore.second)
    ).getTime()
    return ((now - start) / (end - start)) * 100
})

const displayPercent = computed(() => percent.value.toFixed(4))
const widthStyle = computed(() => `${percent.value}%`)
</script>
