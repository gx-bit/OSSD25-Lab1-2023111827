<template>
  <div>
    <el-card shadow="never">
      <el-row justify="space-between">
        <el-col :span="10" :xs="24">
          <div>
            <h2>请选择一个算法：</h2>
            <ul>
              <li v-for="option in options" :key="option.id" @click="selectOption(option)">
                {{ option.name }}
              </li>
            </ul>
            <div v-if="selectedOption">
              <h3>您选择的选项是：{{ selectedOption.name }}</h3>
            </div>
          </div>
        </el-col>
        <el-col :span="8" :xs="24">
          <div class="flex justify-around py-2">
            <div class="mr-7">
              <div class="text-gray mb-2">算法用时</div>
              <div class="text-6">22</div>
            </div>
            <div>
              <div class="text-gray mb-2">CPU利用率</div>
              <div class="text-6">4/10</div>
            </div>
          </div>
        </el-col>
      </el-row>
    </el-card>
    <el-row class="mt-3" :gutter="12">
      <el-col :span="18" :xs="24">
        <el-card shadow="never">
          <div class="flex flex-wrap">
            <div id="app" text-align: center></div>
          </div>
        </el-card>
        <el-card class="mt-3" shadow="never">
          <template #header>
            <div class="flex justify-between">
              <span>数据输入</span>
              <input type="text" v-model="inputData" placeholder="输入数据" />
              <button @click="submitData">提交</button>
              <h3>输出数据：</h3>
              <ul>
                <li v-for="(data, index) in outputData" :key="index">{{ data }}</li>
              </ul>
            </div>
          </template>
        </el-card>
      </el-col>
      <el-col :span="6" :xs="24">
        <el-card shadow="never" class="<sm:mt-3">
          <el-timeline>
            <el-timeline-item
              v-for="(activity, index) in activities"
              :key="index"
              :timestamp="activity.timestamp"
            >
              {{ activity.content }}
            </el-timeline-item>
          </el-timeline>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue';

interface Option {
  id: number;
  name: string;
}
const inputData = ref('');
const outputData = ref<string[]>([]);

// 提交数据的方法
const submitData = () => {
  const trimmedData = inputData.value.trim();
  if (trimmedData) {
    outputData.value.push(trimmedData);
    inputData.value = ''; // 清空输入框
  }
};
const activities = [
  {
    content: '任务一',
    timestamp: 'time'
  },
  {
    content: '任务二',
    timestamp: 'time'
  },
  {
    content: '任务三',
    timestamp: 'time'
  },
  {
    content: '任务四',
    timestamp: 'time'
  },
  {
    content: '任务五',
    timestamp: 'time'
  },
  {
    content: '任务六',
    timestamp: 'time'
  },
  {
    content: '任务七',
    timestamp: 'time'
  }
];
const options = ref<Option[]>([
  { id: 1, name: '算法一' },
  { id: 2, name: '算法二' },
  { id: 3, name: '算法三' },
  { id: 4, name: '算法四' },
  { id: 5, name: '算法五' },
  { id: 6, name: '算法六' }
]);

const selectedOption = ref<Option | null>(null);

function selectOption(option: Option) {
  selectedOption.value = option;
}
</script>

<style lang="scss" scoped>
ul {
  max-height: 200px; /* 设置最大高度 */
  overflow-y: auto;
  list-style-type: none;
  padding: 0;
}

li {
  padding: 10px;
  cursor: pointer;
}

li:hover {
  background-color: #f0f0f0;
}
input {
  height: 50px;
  padding: 10px;
  width: 200px;
  margin-bottom: 10px;
}
button {
  height: 50px;
  padding: 10px 15px;
  border: none;
  border-radius: 5px;
  font-size: 14px;
  color: white;
  cursor: pointer;
  background-color: #61b7ec;
  transform: scale(1.05); /* 鼠标悬停时放大 */
}
</style>
