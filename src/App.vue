<template>
  <div class="app">
    <div class="container">
      <div class="header">
        <button class="back-btn">← Выход</button>
        <div class="stats-row">
          <div class="stat-item">
            <span class="stat-name">Выучено</span>
            <span class="stat-num">{{ learnedCount }}</span>
          </div>
          <div class="stat-item">
            <span class="stat-name">Осталось</span>
            <span class="stat-num">{{ remainingCount }}</span>
          </div>
        </div>
      </div>

      <div class="progress-section">
        <div class="progress-line">
          <div
            class="progress-fill"
            :style="{ width: progressPercent + '%' }"
          ></div>
        </div>
      </div>

      <div class="question-section">
        <div v-if="currentQuestion" class="question-content">
          <div
            class="flip-container"
            @click="toggleFlip"
            :class="{ flipped: isFlipped }"
          >
            <div class="flip-inner">
              <div class="flip-front card">
                <div class="card-body">
                  <p class="label">Вопрос</p>
                  <p class="text">{{ currentQuestion.question }}</p>
                </div>
              </div>
              <div class="flip-back card">
                <div class="card-body">
                  <p class="label">Ответ</p>
                  <p class="text">{{ currentQuestion.answer }}</p>
                </div>
              </div>
            </div>
          </div>

          <div class="buttons">
            <button @click="markAsLearned" class="btn btn-yes">✓ Знаю</button>
            <button @click="skipQuestion" class="btn btn-no">✗ Не знаю</button>
          </div>
        </div>

        <div v-else class="done-section">
          <p class="done-text">✓ Готово!</p>
          <p class="done-desc">Все {{ totalCount }} вопросов выучены</p>
          <button @click="resetProgress" class="btn btn-reset">
            Начать заново
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from "vue";
import { useExamStudy } from "./composables/useExamStudy";

const {
  questions,
  currentIndex,
  learnedIndexes,
  loadQuestions,
  markAsLearned: originalMarkAsLearned,
  skipQuestion: originalSkipQuestion,
  resetProgress: originalResetProgress,
} = useExamStudy();
const isFlipped = ref(false);

loadQuestions();

const totalCount = computed(() => questions.value.length);
const learnedCount = computed(() => learnedIndexes.value.size);
const remainingCount = computed(() => totalCount.value - learnedCount.value);
const progressPercent = computed(() => {
  if (totalCount.value === 0) return 0;
  return Math.round((learnedCount.value / totalCount.value) * 100);
});

const currentQuestion = computed(() => {
  if (currentIndex.value >= questions.value.length) return null;
  return questions.value[currentIndex.value];
});

// Сбрасываем флип при смене вопроса
watch(currentQuestion, () => {
  isFlipped.value = false;
});

const toggleFlip = () => {
  isFlipped.value = !isFlipped.value;
};

const markAsLearned = () => {
  originalMarkAsLearned();
};

const skipQuestion = () => {
  originalSkipQuestion();
};

const resetProgress = () => {
  originalResetProgress();
  isFlipped.value = false;
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app {
  width: 100%;
  min-height: 100vh;
  background: linear-gradient(180deg, #0f172a 0%, #1e293b 100%);
  padding: 16px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Roboto",
    sans-serif;
  color: #e2e8f0;
}

.container {
  width: 100%;
  max-width: 500px;
  margin: 0 auto;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.back-btn {
  background: none;
  border: none;
  color: #94a3b8;
  font-size: 14px;
  cursor: pointer;
  padding: 4px;
  flex-shrink: 0;
  white-space: nowrap;
}

.back-btn:hover {
  color: #cbd5e1;
}

.stats-row {
  display: flex;
  gap: 24px;
  flex-shrink: 0;
}

.stat-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
  text-align: right;
}

.stat-name {
  font-size: 10px;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.stat-num {
  font-size: 22px;
  font-weight: 700;
  color: #f1f5f9;
}

.progress-section {
  margin-bottom: 32px;
}

.progress-line {
  width: 100%;
  height: 3px;
  background: rgba(148, 163, 184, 0.15);
  border-radius: 999px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #3b82f6, #06b6d4);
  border-radius: 999px;
  transition: width 0.4s ease;
}

.question-section {
  background: rgba(30, 41, 59, 0.5);
  border: 1px solid rgba(148, 163, 184, 0.1);
  border-radius: 14px;
  padding: 24px 18px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.question-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.flip-container {
  cursor: pointer;
  perspective: 1200px;
  width: 100%;
  height: 280px;
}

.flip-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.flip-container.flipped .flip-inner {
  transform: rotateY(180deg);
}

.card {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  display: flex;
  align-items: center;
  border-radius: 10px;
  border: 1px solid rgba(148, 163, 184, 0.15);
}

.flip-front {
  background: rgba(59, 130, 246, 0.08);
  transform: rotateY(0deg);
}

.flip-back {
  background: rgba(34, 197, 94, 0.08);
  transform: rotateY(180deg);
}

.card-body {
  padding: 28px;
  text-align: center;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.label {
  font-size: 10px;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.8px;
  display: block;
}

.text {
  font-size: 15px;
  text-align: left;
  font-weight: 600;
  color: #f1f5f9;
  line-height: 1.5;
  word-break: break-word;
  overflow-wrap: break-word;
  white-space: normal;
}

.buttons {
  display: flex;
  gap: 12px;
}

.btn {
  flex: 1;
  padding: 12px 8px;
  font-size: 12px;
  font-weight: 600;
  border: 1px solid;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
  text-transform: uppercase;
  letter-spacing: 0.3px;
  background: none;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.btn:active {
  transform: scale(0.98);
}

.btn-yes {
  color: #86efac;
  border-color: rgba(34, 197, 94, 0.3);
  background: rgba(34, 197, 94, 0.1);
}

.btn-yes:hover {
  background: rgba(34, 197, 94, 0.15);
  border-color: rgba(34, 197, 94, 0.4);
}

.btn-no {
  color: #fca5a5;
  border-color: rgba(239, 68, 68, 0.3);
  background: rgba(239, 68, 68, 0.1);
}

.btn-no:hover {
  background: rgba(239, 68, 68, 0.15);
  border-color: rgba(239, 68, 68, 0.4);
}

.btn-reset {
  color: #93c5fd;
  border-color: rgba(59, 130, 246, 0.3);
  background: rgba(59, 130, 246, 0.1);
  width: 100%;
  margin-top: 8px;
  white-space: normal;
}

.btn-reset:hover {
  background: rgba(59, 130, 246, 0.15);
  border-color: rgba(59, 130, 246, 0.4);
}

.done-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 80px 18px;
  text-align: center;
}

.done-text {
  font-size: 40px;
  font-weight: 700;
  color: #86efac;
}

.done-desc {
  font-size: 14px;
  color: #94a3b8;
  margin-bottom: 8px;
}

@media (max-width: 500px) {
  .app {
    padding: 12px;
  }

  .header {
    margin-bottom: 18px;
    gap: 8px;
  }

  .back-btn {
    font-size: 12px;
    padding: 2px;
  }

  .stats-row {
    gap: 16px;
  }

  .stat-item {
    gap: 2px;
  }

  .stat-name {
    font-size: 9px;
  }

  .stat-num {
    font-size: 18px;
  }

  .progress-section {
    margin-bottom: 24px;
  }

  .question-section {
    padding: 18px 14px;
    gap: 16px;
    border-radius: 12px;
  }

  .question-content {
    gap: 16px;
  }

  .flip-container {
    height: 240px;
  }

  .card-body {
    padding: 22px;
    gap: 10px;
  }

  .label {
    font-size: 9px;
  }

  .text {
    font-size: 13px;
    line-height: 1.4;
  }

  .btn {
    padding: 10px 6px;
    font-size: 11px;
  }

  .buttons {
    gap: 10px;
  }

  .done-section {
    padding: 60px 14px;
  }

  .done-text {
    font-size: 32px;
  }

  .done-desc {
    font-size: 12px;
  }
}

@media (max-width: 380px) {
  .app {
    padding: 10px;
  }

  .header {
    margin-bottom: 16px;
    gap: 6px;
  }

  .back-btn {
    font-size: 11px;
  }

  .stats-row {
    gap: 12px;
  }

  .stat-name {
    font-size: 8px;
  }

  .stat-num {
    font-size: 16px;
  }

  .progress-section {
    margin-bottom: 20px;
  }

  .question-section {
    padding: 14px 12px;
    gap: 14px;
  }

  .question-content {
    gap: 14px;
  }

  .flip-container {
    height: 220px;
  }

  .card-body {
    padding: 18px;
    gap: 8px;
  }

  .label {
    font-size: 8px;
    letter-spacing: 0.6px;
  }

  .text {
    font-size: 12px;
    line-height: 1.3;
  }

  .btn {
    padding: 9px 5px;
    font-size: 10px;
  }

  .buttons {
    gap: 8px;
  }

  .done-text {
    font-size: 28px;
  }

  .done-desc {
    font-size: 11px;
  }

  .done-section {
    padding: 50px 12px;
  }
}
</style>
