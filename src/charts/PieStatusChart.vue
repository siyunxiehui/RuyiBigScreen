<template>
  <div
    ref="chartRef"
    class="chart"
    data-testid="chart-pie"
  />
</template>

<script setup lang="ts">
import * as echarts from 'echarts'
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

import type { CategoryDistribution } from '@/types/dashboard'
import { useElementResize } from '@/utils/resize'

const props = defineProps<{
  data: CategoryDistribution[]
}>()

const chartRef = ref<HTMLElement | null>(null)
let chart: echarts.ECharts | undefined

function renderChart() {
  if (!chartRef.value) {
    return
  }

  chart ??= echarts.init(chartRef.value)
  chart.setOption({
    color: ['#c08f8b', '#9aab8e', '#8ea7b3', '#c4b483'],
    tooltip: { trigger: 'item' },
    legend: {
      bottom: 0,
      itemWidth: 10,
      itemHeight: 10,
      textStyle: { color: '#8a8073' },
    },
    series: [
      {
        name: '分类占比',
        type: 'pie',
        radius: ['45%', '68%'],
        center: ['50%', '45%'],
        label: { color: '#574f45', formatter: '{b}\n{d}%' },
        labelLine: { lineStyle: { color: '#b0a596' } },
        data: props.data,
      },
    ],
  })
}

onMounted(renderChart)
watch(() => props.data, renderChart, { deep: true })
useElementResize(chartRef, () => chart?.resize())

onBeforeUnmount(() => chart?.dispose())
</script>
