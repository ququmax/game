<script setup>
import { ref } from 'vue'

const students = [
  '杨浩', '麻家烨', '黄楠', '李江涛', '刘垂铭', '蔡大炜', '应奇诺',
  '张锋', '赵煊淇', '孙佳豪', '潘杰', '胡宸铭', '王泽来', '李嘉焓',
  '何瑾仪', '郑廉杰', '郭羿', '帅泽鑫', '潘炳麟', '曾瑞相', '彭潆萱',
  '陈宏辉', '杨少杰', '金一杨', '林珂宇', '庞雨茹', '郑佳鋆', '胡庆琪',
  '陆奕玮', '虞家成', '卢瑶琦', '康家欣', '徐郑浩', '卢宇', '蒋辛慧',
  '郑忠捷', '俞铠'
]

const currentName = ref('点击开始')
const isRolling = ref(false)
const selectedHistory = ref([])
let rollTimer = null

const startRoll = () => {
  if (isRolling.value) {
    isRolling.value = false
    clearInterval(rollTimer)
    if (currentName.value && currentName.value !== '点击开始') {
      selectedHistory.value.unshift(currentName.value)
      if (selectedHistory.value.length > 10) {
        selectedHistory.value.pop()
      }
    }
  } else {
    isRolling.value = true
    rollTimer = setInterval(() => {
      const randomIndex = Math.floor(Math.random() * students.length)
      currentName.value = students[randomIndex]
    }, 50)
  }
}

const reset = () => {
  isRolling.value = false
  clearInterval(rollTimer)
  currentName.value = '点击开始'
  selectedHistory.value = []
}
</script>

<template>
  <div class="container">
    <div class="bg-particles">
      <div class="particle" v-for="n in 20" :key="n"></div>
    </div>
    
    <h1 class="title">
      <span class="glow">班级点名</span>
    </h1>
    <p class="subtitle">共 {{ students.length }} 人</p>
    
    <div class="display-box" :class="{ rolling: isRolling, selected: !isRolling && currentName !== '点击开始' }">
      <div class="glow-ring"></div>
      <span class="name">{{ currentName }}</span>
    </div>

    <div class="buttons">
      <button class="btn primary" :class="{ stop: isRolling }" @click="startRoll">
        <span class="btn-text">{{ isRolling ? '停止' : '开始' }}</span>
        <span class="btn-glow"></span>
      </button>
      <button class="btn secondary" @click="reset">
        <span class="btn-text">重置</span>
      </button>
    </div>

    <div class="history" v-if="selectedHistory.length > 0">
      <h3>已选记录</h3>
      <div class="history-list">
        <span v-for="(name, index) in selectedHistory" :key="index" class="history-item" :style="{ animationDelay: index * 0.05 + 's' }">
          {{ name }}
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  min-height: 100vh;
  padding: 40px 20px;
  text-align: center;
  background: linear-gradient(135deg, #0c0c1e 0%, #1a1a3e 50%, #0f0f2a 100%);
  color: #fff;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  position: relative;
  overflow: hidden;
}

/* 背景粒子 */
.bg-particles {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  pointer-events: none;
}

.particle {
  position: absolute;
  width: 4px;
  height: 4px;
  background: rgba(100, 200, 255, 0.6);
  border-radius: 50%;
  animation: float 15s infinite;
}

.particle:nth-child(odd) {
  background: rgba(200, 100, 255, 0.5);
}

@keyframes float {
  0%, 100% {
    transform: translateY(100vh) scale(0);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    transform: translateY(-100vh) scale(1);
    opacity: 0;
  }
}

.particle:nth-child(1) { left: 5%; animation-delay: 0s; animation-duration: 12s; }
.particle:nth-child(2) { left: 10%; animation-delay: 1s; animation-duration: 14s; }
.particle:nth-child(3) { left: 15%; animation-delay: 2s; animation-duration: 11s; }
.particle:nth-child(4) { left: 20%; animation-delay: 0.5s; animation-duration: 16s; }
.particle:nth-child(5) { left: 25%; animation-delay: 3s; animation-duration: 13s; }
.particle:nth-child(6) { left: 30%; animation-delay: 1.5s; animation-duration: 15s; }
.particle:nth-child(7) { left: 35%; animation-delay: 4s; animation-duration: 12s; }
.particle:nth-child(8) { left: 40%; animation-delay: 2.5s; animation-duration: 14s; }
.particle:nth-child(9) { left: 45%; animation-delay: 0.8s; animation-duration: 11s; }
.particle:nth-child(10) { left: 50%; animation-delay: 3.5s; animation-duration: 16s; }
.particle:nth-child(11) { left: 55%; animation-delay: 1.2s; animation-duration: 13s; }
.particle:nth-child(12) { left: 60%; animation-delay: 4.5s; animation-duration: 15s; }
.particle:nth-child(13) { left: 65%; animation-delay: 0.3s; animation-duration: 12s; }
.particle:nth-child(14) { left: 70%; animation-delay: 2.8s; animation-duration: 14s; }
.particle:nth-child(15) { left: 75%; animation-delay: 1.8s; animation-duration: 11s; }
.particle:nth-child(16) { left: 80%; animation-delay: 3.2s; animation-duration: 16s; }
.particle:nth-child(17) { left: 85%; animation-delay: 0.6s; animation-duration: 13s; }
.particle:nth-child(18) { left: 90%; animation-delay: 4.2s; animation-duration: 15s; }
.particle:nth-child(19) { left: 95%; animation-delay: 2.2s; animation-duration: 12s; }
.particle:nth-child(20) { left: 98%; animation-delay: 1.6s; animation-duration: 14s; }

.title {
  font-size: 2.8rem;
  font-weight: 700;
  margin-bottom: 8px;
  position: relative;
}

.glow {
  background: linear-gradient(90deg, #64d2ff, #a78bfa, #f472b6, #64d2ff);
  background-size: 300% 100%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: gradient-shift 4s linear infinite;
}

@keyframes gradient-shift {
  0% { background-position: 0% 50%; }
  100% { background-position: 300% 50%; }
}

.subtitle {
  font-size: 1rem;
  color: rgba(255,255,255,0.5);
  margin-bottom: 50px;
}

.display-box {
  width: 320px;
  height: 120px;
  margin: 0 auto 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  border: 2px solid rgba(255,255,255,0.1);
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.glow-ring {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(from 0deg, transparent, rgba(100, 210, 255, 0.3), transparent, rgba(167, 139, 250, 0.3), transparent);
  opacity: 0;
  animation: none;
}

.display-box.rolling .glow-ring {
  opacity: 1;
  animation: spin 2s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.display-box.rolling {
  border-color: rgba(100, 210, 255, 0.5);
  box-shadow: 0 0 40px rgba(100, 210, 255, 0.3), inset 0 0 30px rgba(100, 210, 255, 0.1);
}

.display-box.selected {
  border-color: rgba(52, 211, 153, 0.6);
  box-shadow: 0 0 50px rgba(52, 211, 153, 0.4), inset 0 0 30px rgba(52, 211, 153, 0.1);
  animation: celebrate 0.5s ease;
}

@keyframes celebrate {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.name {
  font-size: 2.5rem;
  font-weight: 700;
  letter-spacing: 6px;
  position: relative;
  z-index: 1;
  text-shadow: 0 0 20px rgba(255,255,255,0.3);
}

.buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-bottom: 60px;
}

.btn {
  padding: 16px 50px;
  font-size: 1.1rem;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 600;
  position: relative;
  overflow: hidden;
}

.btn-text {
  position: relative;
  z-index: 1;
}

.btn.primary {
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  color: white;
  box-shadow: 0 4px 20px rgba(99, 102, 241, 0.4);
}

.btn.primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 30px rgba(99, 102, 241, 0.5);
}

.btn.primary.stop {
  background: linear-gradient(135deg, #f43f5e, #ec4899);
  box-shadow: 0 4px 20px rgba(244, 63, 94, 0.4);
}

.btn.primary.stop:hover {
  box-shadow: 0 8px 30px rgba(244, 63, 94, 0.5);
}

.btn-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
  animation: shimmer 2s infinite;
}

@keyframes shimmer {
  0% { left: -100%; }
  100% { left: 100%; }
}

.btn.secondary {
  background: rgba(255,255,255,0.1);
  color: rgba(255,255,255,0.7);
  border: 1px solid rgba(255,255,255,0.2);
}

.btn.secondary:hover {
  background: rgba(255,255,255,0.15);
  color: white;
  transform: translateY(-3px);
}

.history {
  max-width: 600px;
  margin: 0 auto;
}

.history h3 {
  font-size: 0.9rem;
  font-weight: 500;
  margin-bottom: 20px;
  color: rgba(255,255,255,0.4);
  text-transform: uppercase;
  letter-spacing: 3px;
}

.history-list {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
}

.history-item {
  padding: 10px 20px;
  background: rgba(255,255,255,0.08);
  border-radius: 30px;
  font-size: 0.95rem;
  color: rgba(255,255,255,0.8);
  border: 1px solid rgba(255,255,255,0.1);
  animation: fadeIn 0.3s ease backwards;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px) scale(0.9);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
</style>
