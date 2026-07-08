<template>
  <div
    ref="chartRef"
    class="chart"
    data-testid="chart-radar"
  />
</template>

<script setup lang="ts">
import * as echarts from 'echarts'
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

import type { RadarData } from '@/types/dashboard'
import { useElementResize } from '@/utils/resize'

const props = defineProps<{
  data: RadarData
}>()

const chartRef = ref<HTMLElement | null>(null)
let chart: echarts.ECharts | undefined

function renderChart() {
  if (!chartRef.value) {
    return
  }

  chart ??= echarts.init(chartRef.value)
  chart.setOption({
    color: ['#8ea7b3'],
    radar: {
      center: ['50%', '54%'],
      radius: '68%',
      indicator: props.data.indicators,
      axisName: { color: '#574f45' },
      splitArea: { areaStyle: { color: ['rgba(142,167,179,0.06)', 'transparent'] } },
      axisLine: { lineStyle: { color: 'rgba(120, 110, 96, 0.26)' } },
      splitLine: { lineStyle: { color: 'rgba(120, 110, 96, 0.18)' } },
    },
    series: [
      {
        type: 'radar',
        data: [{ name: '能力指数', value: props.data.values }],
        areaStyle: { color: 'rgba(142, 167, 179, 0.24)' },
        lineStyle: { width: 2 },
        symbolSize: 5,
      },
    ],
  })
}

onMounted(renderChart)
watch(() => props.data, renderChart, { deep: true })
useElementResize(chartRef, () => chart?.resize())

onBeforeUnmount(() => chart?.dispose())
</script>
