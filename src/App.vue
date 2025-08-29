<script>
import axios from 'axios';

export default {
  data() {
    return {
      city: "",
      error: "",
      info: null,
    };
  },
  computed: {
    cityName() {
      return '"' + this.city + '"!'
    },
    cityTemp() {
      return 'Temperature: ' + this.info.main.temp + "°C"
    },
    cityFeelsLike() {
      return 'Feels Like: ' + this.info.main.feels_like + "°C"
    },
    cityHumidity() {
      return 'Humidity: ' + this.info.main.humidity + "%"
    },
    cityWind() {
      return 'Wind Speed: ' + this.info.wind.speed + " m/s"
    },
    cityWeather() {
      return 'Weather: ' + this.info.weather[0].main
    }
  },
  methods: {
    getWeather() {
      if (this.city.trim().length < 2) {
        this.error = "Please enter a valid city name.";
        return false;
      }

      this.error = "";

      axios.get(`https://api.openweathermap.org/data/2.5/weather?q=${this.city}&units=metric&appid=492fc802ac01f06b8e71c9c29d3e13f3`)
        .then(res => (this.info = res.data))

    }
  }
}
</script>

<template>
  <div class="wrapper">
    <h1 class="title">Weather Forecast</h1>
    <p class="subtitle">Know the weather in {{ city == "" ? "your city!" : cityName }}</p>
    <input type="text" v-model="city" placeholder="Enter city name" />
    <button @click="getWeather()" v-if="city != ''">Get Weather</button>
    <button v-else disabled>Enter the city name!</button>
    <p class="error">{{ error }}</p>
    <div v-if="info != null" class="info">
      <p>{{ cityTemp }}</p>
      <p>{{ cityFeelsLike }}</p>
      <p>{{ cityHumidity }}</p>
      <p>{{ cityWind }}</p>
      <p>{{ cityWeather }}</p>
    </div>
  </div>
</template>

<style scoped>
.error {
  color: red;
  margin-top: 20px;
  font-family: 'Arial', sans-serif;
}

.wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 900px;
  height: 900px;
  background-color: #333;
  border-radius: 10px;
  padding: 40px;
}

.wrapper button:disabled {
  background-color: grey;
  cursor: not-allowed;
}

.title {
  text-align: center;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Arial', sans-serif;
  color: #fff;
  margin-bottom: 20px;
}

.subtitle {
  text-align: center;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Arial', sans-serif;
  color: #fff;
  margin-bottom: 40px;
}

input {
  width: 300px;
  height: 40px;
  border-radius: 5px;
  border: none;
  padding: 0 10px;
  margin-bottom: 20px;
  font-size: 16px;
  outline: none;
  background-color: #326b5d5b;
  color: #fff;
}

button {
  width: 200px;
  height: 40px;
  border-radius: 5px;
  border: none;
  background-color: #009f32;
  color: #fff;
  font-size: 16px;
  cursor: pointer;
}

.info {
  color: #d7d7d7;
  margin-top: 20px;
  font-family: 'Arial', sans-serif;
  font-weight: 500;
  font-size: 20px;
  word-spacing: 10px;
  display: flex;
  flex-direction: column;
  gap: 30px;
}
</style>
