<template>
  <div class="active-user">
    <h2>{{ user.name }}</h2>
    <h3>{{ user.age }}</h3>
  </div>
</template>

<script>
export default {
  name: 'ActiveUser',
  props: ['user']
}
</script>

<style scoped>
.active-user {
  border: 1px solid #ccc;
  padding: 20px;
  margin: 20px;
  border-radius: 8px;
  background-color: #f9f9f9;
}

h2 {
  color: #333;
  margin-bottom: 10px;
}

h3 {
  color: #666;
  margin: 0;
}
</style>
