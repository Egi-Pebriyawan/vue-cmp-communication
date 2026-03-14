<template>
  <div id="app">
    <h1>Vue Component Communication</h1>
    <div class="container">
      <ActiveUser :user="user" />
      <UserData @update-user="updateUserData" />
    </div>
  </div>
</template>

<script>
import ActiveUser from './components/ActiveUser.vue'
import UserData from './components/UserData.vue'

export default {
  name: 'App',
  components: {
    ActiveUser,
    UserData
  },
  data() {
    return {
      user: {
        name: '',
        age: ''
      }
    }
  },
  methods: {
    updateUserData(userData) {
      this.user = userData
    }
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  color: #42b983;
  margin-bottom: 30px;
}

.container {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}
</style>
