<!--
 * @Author: NMTuan
 * @Email: NMTuan@qq.com
 * @Date: 2024-02-20 16:11:39
 * @LastEditTime: 2024-03-31 15:53:17
 * @LastEditors: NMTuan
 * @Description: 
 * @FilePath: \timeNow\components\header\index.vue
-->
<template>
    <div class="flex items-center w-full pt-6 px-6 overflow-hidden">
        <div class="flex-1 text-[32px] text-white truncate">
            {{ settingStore.motto }}
        </div>
        <div class="flex-shrink-0 opacity-0 transition-all group-hover:opacity-100">
            <HeaderIcon name="i-ri-github-line" href="https://github.com/ghostcode/timeNow"></HeaderIcon>

            <HeaderToggleFullScreen />

            <HeaderRemind />
            <HeaderSetting />
        </div>
    </div>
</template>
<script setup>
const settingStore = useSettingStore()
</script>
