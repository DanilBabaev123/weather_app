<script>
import axios from 'axios';

export default {
  data() {
    return {
      city: '',
      weather: null,
      info: null
    }
  },
  computed: {
    CityName() {
      return this.city == '' ? 'вашем городе' : this.city;
    },
    showTemp() {
    return "Температура:" + this.info.main.temp + "°C";
    },
    feelTemp() {
      return "Ощущается как:" + this.info.main.feels_like + "°C";
    },
    showMinTemp() {
      return "Минимальная температура:" + this.info.main.temp_min + "°C";
    },
    showMaxTemp() {
      return "Максимальная температура:" + this.info.main.temp_max + "°C";
    }
  },

  methods: {
    getWeather() {
      axios.get(`https://api.openweathermap.org/data/2.5/weather?q=${this.city}&units=metric&appid=f341a6193b174307797b5fbbc4545c5d`)
      .then(res => {
        this.info = res.data; 
      })
      .catch(err => {
        console.error(err);
        this.error = 'Ошибка при запросе погоды';
      });
  }
  }
}



</script>

<template>
  <div class="wrapper">
    <h1>Приложение погоды</h1>
    <p>Узнать погоду в {{ CityName }}</p>

    <input type="text" @input="this.city = $event.target.value" placeholder="Введите название города" />
    <button type="button" @click="getWeather" >Узнать погоду</button>
    
    <div v-if="info != null">
      <p>{{ showTemp }}</p>
      <p>{{ feelTemp }}</p>
      <p>{{ showMinTemp }}</p>
      <p>{{ showMaxTemp }}</p>
    </div>
    
  
  </div>

</template>

<style scoped>


.wrapper {
  width: 900px;
  height: 500px;
  border-radius: 50px;
  background: #FFB6C1;
  padding: 20px;
  text-align: center;
  color: #008080;
  font-family: 'Snell Roundhand', cursive;
}

.wrapper h1 {
  margin-top: 20px; 
}

.wrapper p {
  margin-top: 20px; 
  font-size: 18px;
}

.wrapper input {
  margin-top: 30px; 
  margin-left: 20px;
  background: #DB7093;
  padding: 10px;
  width: 300px;
  border-radius: 20px;
  border: none;
}

.wrapper input:focus {
  outline: none;
  box-shadow: 0 0 5px #DB7093;
}

.wrapper button {
  margin-top: 30px; 
  margin-left: 20px;
  background: #DB7093;
  padding: 5px 10px;
  border-radius: 20px;
  border: none;
  color: #008080;
  font-size: 16px;
  font-family: 'Snell Roundhand', cursive;
}

.wrapper button:hover {
  background: #C71585;
  cursor: pointer;
  color: #20B2AA;
}




</style>
