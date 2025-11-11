<template>
  <div> 
    <h2>REGISTRATION FORM</h2>

    <form @submit.prevent="submitForm">
      <label>Name</label>
      <input 
        type="text" 
        v-model="name" 
        placeholder="Enter your name"
      />

      <label>Email</label>
      <input 
        type="email" 
        v-model="email" 
        placeholder="Enter your email"
      />

      <button type="submit">Submit</button>
    </form>

    <div v-if="submitted">
      <h3>You submitted:</h3>
      <p><strong>Name:</strong> {{ name }}</p>
      <p><strong>Email:</strong> {{ email }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: "SampleForm",
  data() {
    return {
      name: "",
      email: "",
      submitted: false,
    };
  },
  methods: {
    submitForm() {
      this.submitted = true;
      console.log("Form submitted");
      console.log("Name:", this.name);
      console.log("Email:", this.email);
    },
  },
};
</script>

<style>
form { 
  max-width: 300px;
  margin: 20px auto;
  padding: 10px;
  background: yellow;
  border-radius: 8px;
}

label {
  display: block;
  margin-top: 10px;
}

input {
  width: 100%;
  padding: 6px;
  margin-top: 4px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  margin-top: 10px;
  padding: 8px;
  background: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background: #369970;
}

footer {
  background: #8888;
}
</style>
