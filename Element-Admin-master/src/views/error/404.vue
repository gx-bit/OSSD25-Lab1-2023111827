<template>
  <div id="app">
    <h1>设备和任务状态监控</h1>
    <div class="container">
      <!-- 设备状态表格 -->
      <div class="panel">
        <h2>设备状态</h2>
        <table>
          <thead>
            <tr>
              <th>设备</th>
              <th>调度模式</th>
              <th>状态</th>
              <th>正在执行的任务</th>
              <th>完成任务数</th>
              <th>操作</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="device in devices" :key="device.name">
              <td>{{ device.name }}</td>
              <td>{{ schedulingMethod(device.way) }}</td>
              <td>{{ device.status }}</td>
              <td>{{ device.current_task || 'None' }}</td>
              <td>{{ device.completed_tasks }}</td>
              <td><button @click="removeDevice(device.name)">删除</button></td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- 已提交任务表格 -->
      <div class="panel">
        <h2>已提交任务</h2>
        <table>
          <thead>
            <tr>
              <th>任务</th>
              <th>状态</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="task in tasks" :key="task.name">
              <td>{{ task.name }}</td>
              <td>{{ task.status }}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- 任务发布栈 -->
      <div class="panel">
        <h2>任务发布栈</h2>
        <textarea readonly cols="40" rows="15">
          {{ taskPublishStack }}
        </textarea>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      devices: [], // 从后端获取设备数据
      tasks: [] // 从后端获取任务数据
    };
  },
  computed: {
    taskPublishStack() {
      return this.tasks.map(task => task.name).join(', ');
    }
  },
  methods: {
    fetchDeviceData() {
      this.devices = [
        { name: 'Device 1', way: 0, status: 'Active', current_task: 'Task 1', completed_tasks: 5 },
        { name: 'Device 2', way: 1, status: 'Inactive', current_task: 'Task 2', completed_tasks: 3 },
        // 添加更多设备
      ];
    },
    fetchTaskData() {
      this.tasks = [
        { name: 'Task 1', status: 'Running' },
        { name: 'Task 2', status: 'Pending' },
        // 添加更多任务
      ];
    },
    removeDevice(deviceName) {
      this.devices = this.devices.filter(device => device.name !== deviceName);
    },
    schedulingMethod(way) {
      return ['优先级调度', '轮询调度', '最短作业优先'][way];
    }
  },
  mounted() {
    this.fetchDeviceData();
    this.fetchTaskData();
    setInterval(() => {
      this.fetchDeviceData();
      this.fetchTaskData();
    }, 5000); // 注意修改时间间隔，以免太频繁
  }
}
</script>

<style scoped>
.container {
  display: flex;
}
.panel {
  flex: 1;
  margin: 10px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
table {
  width: 100%;
  border-collapse: collapse;
}
th, td {
  padding: 8px;
  text-align: left;
  border-bottom: 1px solid #ddd;
}
textarea {
  width: 100%;
  height: 100%;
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
