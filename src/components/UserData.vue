<template>
  <div class="user-data">
    <div class="form-group">
      <label for="name">Name:</label>
      <input 
        id="name" 
        type="text" 
        v-model="localName"
        @input="updateUser"
      />
    </div>
    <div class="form-group">
      <label for="age">Age:</label>
      <input 
        id="age" 
        type="number" 
        v-model="localAge"
        @input="updateUser"
      />
    </div>
  </div>
</template>

<script>
export default {
  name: 'UserData',
  data() {
    return {
      localName: '',
      localAge: ''
    }
  },
  methods: {
    updateUser() {
      this.$emit('update-user', {
        name: this.localName,
        age: this.localAge
      })
    }
  }
}
</script>

<style scoped>
.user-data {
  border: 1px solid #ccc;
  padding: 20px;
  margin: 20px;
  border-radius: 8px;
  background-color: #f0f0f0;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  color: #333;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

input:focus {
  outline: none;
  border-color: #42b983;
}
</style>
