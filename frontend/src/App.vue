<template>
  <div id="app">
    <h1>Vue Deploy Test</h1>
    <button @click="fetchData" :disabled="loading">
      {{ loading ? '请求中...' : '请求后端数据' }}
    </button>
    <div v-if="data" class="result">
      <h3>后端返回的数据：</h3>
      <p>{{ data }}</p>
    </div>
    <div v-if="error" class="error">
      <h3>错误：</h3>
      <p>{{ error }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      data: null,
      error: null,
      loading: false
    }
  },
  methods: {
    async fetchData() {
      this.loading = true;
      this.error = null;
      this.data = null;
      
      try {
        const response = await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/data`);
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        const result = await response.text();
        this.data = result;
      } catch (err) {
        this.error = err.message;
        console.error('请求失败:', err);
      } finally {
        this.loading = false;
      }
    }
  }
}
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  max-width: 600px;
  margin: 50px auto;
  padding: 20px;
  text-align: center;
}

button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 4px;
  cursor: pointer;
  margin: 20px 0;
}

button:hover:not(:disabled) {
  background-color: #369870;
}

button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.result {
  margin-top: 20px;
  padding: 15px;
  background-color: #f0f8ff;
  border-radius: 4px;
  border: 1px solid #42b883;
}

.error {
  margin-top: 20px;
  padding: 15px;
  background-color: #fff0f0;
  border-radius: 4px;
  border: 1px solid #ff6b6b;
  color: #d63031;
}
</style>