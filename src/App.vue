<template>
  <div id="app">
    <!-- <user-view></user-view> -->
    <router-view></router-view>
  </div>
</template>

<script>
// import QuestionView from './views/element/QuestionView.vue';

// import UserView from "./views/element/UserView.vue";
export default{
  // components:{QuestionView},
  data(){
    return{
      message:"hello vue",
    };
  },
  methods:{

  }
};

</script>

<style>
/* #app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
} */
</style>
