<template>
  <div>
    <el-card shadow="never">
      <el-row justify="space-between">
        <el-col :span="10" :xs="24">
          <div class="flex h-full py-2">
            <img
              class="w-20 h-20 mr-5 rounded-full border border-borderColor"
              src="@/assets/image/avatar.jpg"
              alt=""
            />
            <div>
              <h3 class="mb-2">名称</h3>
              <p class="text-sm text-gray">个性签名</p>
            </div>
          </div>
        </el-col>
        <el-col :span="8" :xs="24">
          <div class="flex justify-around py-2">
            <div class="mr-7">
              <div class="text-gray mb-2">消息</div>
              <div class="text-6">22</div>
            </div>
            <div>
              <div class="text-gray mb-2">代办</div>
              <div class="text-6">4/10</div>
            </div>
            <div>
              <div class="text-gray mb-2">项目</div>
              <div class="text-6">10</div>
            </div>
          </div>
        </el-col>
      </el-row>
    </el-card>
    <el-row class="mt-3" :gutter="12">
      <el-col :span="18" :xs="24">
        <el-card shadow="never">
          <div class="flex flex-wrap">
            <div id="app" text-align: center>
              <h1 align-items: center>添加模型</h1>
              <div v-for="(input, index) in inputs" :key="index" class="input-group">
               <input v-model="input.value" placeholder="输入内容" />
               <button class="remove-button" @click="removeInput(index)">删除</button>
              </div>
              <button class="add-button" @click="addInput">添加</button>
            </div>
            <div
              v-for="(item, index) in list"
              :key="index"
            >
              <div class="flex items-center">
                <img :src="item.img" alt="" class="h-14 w-14 mb-1" />
                <span class="ml-2 text-xl">{{ item.name }}</span>
              </div>
              <p>{{ item.desc }}</p>
            </div>
          </div>
        </el-card>
        <el-card class="mt-3" shadow="never">
          <template #header>
            <div class="flex justify-between">
              <span>动态</span>
              <el-button type="primary" link>更多</el-button>
            </div>
          </template>
          <div
            v-for="(item, index) in dynamicList"
            :key="index"
            class="flex mb-4 border-b border-borderColor last:border-0"
          >
            <div>
              <img src="@/assets/image/avatar.jpg" class="w-10 mb-2 h-10 rounded-full" alt="" />
            </div>
            <div class="ml-4">
              <div>{{ item.desc }}</div>
              <div>{{ item.timestamp }}</div>
            </div>
          </div>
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

const activities = [
  {
    content: '每天写一点',
    timestamp: '2023-9-13'
  },
  {
    content: '完善权限角色菜单',
    timestamp: '2023-9-10'
  },
  {
    content: '封装表格hooks',
    timestamp: '2023-9-5'
  },
  {
    content: '改写菜单样式',
    timestamp: '2023-9-1'
  },
  {
    content: '多语言支持',
    timestamp: '2023-8-26'
  },
  {
    content: '工程化搭建',
    timestamp: '2023-8-14'
  },
  {
    content: '项目创建',
    timestamp: '2023-8-1'
  }
];
const dynamicList = [
  {
    desc: '模型一',
    timestamp: '2023-9-13'
  },
  {
    desc: '模型二',
    timestamp: '2023-9-12'
  },
  {
    desc: '模型三',
    timestamp: '2023-9-10'
  },
  {
    desc: '模型四',
    timestamp: '2023-9-6'
  },
  {
    desc: '模型五',
    timestamp: '2023-9-1'
  }
];
import { ref } from 'vue';

// 初始化一个响应式数组
const inputs = ref([{ value: '' }]);

// 添加新的输入块
function addInput() {
  inputs.value.push({ value: '' });
}

// 删除指定的输入块
function removeInput(index: number) {
  inputs.value.splice(index, 1);
}
</script>

<style lang="scss" scoped>
.input-group {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
}

input {
  padding: 8px;
  margin-right: 10px;
  border: 2px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

/* 按钮样式 */
.add-button,
.remove-button {
  padding: 10px 15px;
  border: none;
  border-radius: 5px;
  font-size: 14px;
  color: white;
  cursor: pointer;
  transition: background-color 0.3s ease, transform 0.3s ease;
}

/* 添加按钮样式 */
.add-button {
  background-color: #61b7ec; /* 绿色 */
}

.add-button:hover {
  background-color: #61b7ec; /* 更深的绿色 */
  transform: scale(1.05); /* 鼠标悬停时放大 */
}

/* 删除按钮样式 */
.remove-button {
  background-color: #61b7ec; /* 红色 */
  margin-left: 10px; /* 增加左边距 */
}

.remove-button:hover {
  background-color: #61b7ec; /* 更深的红色 */
  transform: scale(1.05); /* 鼠标悬停时放大 */
}
</style>
