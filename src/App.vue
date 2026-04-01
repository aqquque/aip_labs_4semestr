<!-- ВВЕДЕНИЕ -->

<script setup>
import HelloWorld from './components/HelloWorld.vue'
import TheWelcome from './components/TheWelcome.vue'
</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <HelloWorld msg="You did it!" />
    </div>
  </header>

  <main>
    <TheWelcome />
  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style> 


<script>
	export default {
		name: 'App',
	}
  
</script>

<template>
	<div>
		<h1>Это заголовок первого уровня</h1>
		<h2>Это заголовок второго уровня</h2>
	</div>
</template> 


<template>
	<p>{{ name }}</p>
	<p>{{ surn }}</p>
</template>

<script>
export default {
	data() {
		return {
			name: 'john',
			surn: 'smit',
		}
	}
}
</script> 


<template>
	<div>
		<a :href="href">{{ text }}</a>
	</div>
</template>

<script>
export default {
	data() {
		return {
			text: 'page',
			href: 'page.html',
		}
	}
}
</script> 

<script>
export default {
	data() {
		return {
      num: 5,
		}
	}
}
</script> 

<template>
  {{ num ** 2 }}
</template>

<script>
export default {
	data() {
		return {
      num1: 1,
      num2: 2,
      num3: 3,
		}
	}
}
</script> 

<template>
  {{ num1 + num2 + num3 }}
</template> 

<script>
export default {
	data() {
		return {
			arr: ['x', 'y', 'z'],
		}
	}
}
</script>

<template>
	<p>{{ arr[0] }}</p>
	<p>{{ arr[1] }}</p>
	<p>{{ arr[2] }}</p>
</template> 

<script>
export default {
	data() {
		return {
			arr: [1, 2, 3],
		}
	}
}
</script>
<template>
  <div>
    <p> {{ arr[0] + arr[1] + arr[2]}}</p>
  </div>
</template> 

<script>
export default {
data() {
	return {
		obj: {x: 1, y: 2, z: 3},
	}
}
}
</script>
<template>
  <div>
    {{ obj['x'] + obj['y'] + obj['z'] }}
  </div>
</template> 

<script>
export default {
  data() {
    return {
    }
  },
  methods: {
    showDate() {
      const currentDate = new Date();
      alert(currentDate);
    }
  }
}
</script>
<template>
  <div>
    {{ showDate() }}
  </div>
</template> 

<script>
export default {
  data() {
    return {
    }
  },
  methods: {
    showDate() {
      const currentDate = new Date();
      alert(currentDate);
    }
  }
}
</script>
<template>
  <div>
     <button @click="showDate">Показать дату</button> 
  </div>
</template> 

<script>
export default{
  data (){
    return{
      num1: 1,
      num2: 2,
    }
  },
methods: {
    showSum() {
      alert(this.num1 + this.num2);
    }
  }
}
</script>
<template>
  <div>
    {{ showSum() }}
  </div>
</template> 

<script>
export default {
  methods: {
    showSquare() {
      const userInput = prompt('Введите число:');
      if (userInput !== null && userInput !== '') {
        const number = Number(userInput);
        if (!isNaN(number)) {
          alert(number * number);
        } else {
          alert('Пожалуйста, введите корректное число');
        }
      }
    }
  }
}
</script>

<template>
  <div>
    <button @click="showSquare(7)">Квадрат числа</button>
  </div>
</template> 

<script>
export default {
  methods: {
    showSquare(number) {
      alert(number * number);
    }
  }
}
</script>
<template>
  <div>
    <button @click="showSquare(2)">Показать квадрат числа 2</button> <br>
    <button @click="showSquare(3)">Показать квадрат числа 3</button>
  </div>
</template> 

<script>
export default {
  data() {
    return {
      text: 'Hi!' 
    }
  }
}
</script>

<template>
  <div>
    <p>{{ text }}</p>
  </div>
</template> 

<script>
export default {
  data() {
    return {
      text: 'Hi!'
    }
  },
  methods: {
    changeText() {
      this.text = '!!!!!';
    }
  }
}
</script>

<template>
  <div>
    <p>{{ text }}</p>
    <button @click="changeText">Изменить текст</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      text: 'Начальный текст'
    }
  },
  methods: {
    setTextFirst() {
      this.text = 'Первый текст';
    },
    setTextSecond() {
      this.text = 'Второй текст';
    }
  }
}
</script>
<template>
  <div>
    <p>{{ text }}</p>
    <button @click="setTextFirst">Установить первый текст</button>
    <button @click="setTextSecond">Установить второй текст</button>
  </div>
</template> 

<script>
export default {
  data() {
    return {
      cost: 100,    
      amount: 5    
    }
  },
  computed: {
    price() {
      return this.cost * this.amount;
    }
  }
}
</script>
<template>
  <div>
    <p>Цена одного продукта: {{ cost }} руб.</p>
    <p>Количество: {{ amount }} шт.</p>
    <p>Полная стоимость: {{ price }} руб.</p>
  </div>
</template>

<!-- УСЛОВИЯ -->
 
<template>
  <div>
    <p v-if="visible">Первый абзац</p>
    <p v-else>Второй абзац</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      visible: true 
    }
  }
}
</script> 

<template>
	<p v-if="!hidden">text</p>
</template>
<script>
export default {
  data() {
    return {
      hidden: false
    }
  }
}
</script> 

<template>
  <div>
    <p v-if="isVisible">Буууууу</p>
    <button @click="showParagraph">Показать абзац</button>
  </div>
</template>
<script>
export default {
  data() {
    return {
      isVisible: false
    }
  },
  methods: {
    showParagraph() {
      this.isVisible = true; 
    }
  }
}
</script> 

<template>
  <div>
    <p v-if="isVisible">!!!!!!!!!!</p>
    <button @click="showParagraph">Показать</button> <br>
    <button @click="hideParagraph">Скрыть</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isVisible: false
    }
  },
  methods: {
    showParagraph() {
      this.isVisible = true;
    },
    hideParagraph() {
      this.isVisible = false;
    }
  }
}
</script> 

<template>
  <div>
    <p v-if="isVisible">!!!!</p>
    <p v-else style="color: gray">????</p>
    <button v-if="isVisible" @click="isVisible = false">Скрыть</button>
    <button v-else @click="isVisible = true">Показать</button>
  </div>
</template>
<script>
export default {
  data() {
    return {
      isVisible: false
    }
  }
}
</script> 

<template>
  <div>
    <button @click="toggle1">toggle 1</button> <br>
    <p v-if="visible1">Первый абзац</p>
    <button @click="toggle2">toggle 2</button> <br>
    <p v-if="visible2">Второй абзац</p>
    <button @click="toggle3">toggle 3</button> <br>
    <p v-if="visible3">Третий абзац</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      visible1: false,
      visible2: false,
      visible3: false
    }
  },
  methods: {
    toggle1() {
      this.visible1 = !this.visible1;
    },
    toggle2() {
      this.visible2 = !this.visible2;
    },
    toggle3() {
      this.visible3 = !this.visible3;
    }
  }
}
</script> 

<template>
  <div>
    <button @click="toggle1">
      {{ visible1 ? 'Скрыть первый' : 'Показать первый' }}
    </button>
    <p v-if="visible1">Первый абзац текста</p>
    <button @click="toggle2">
      {{ visible2 ? 'Скрыть второй' : 'Показать второй' }}
    </button>
    <p v-if="visible2">Второй абзац текста</p>
    <button @click="toggle3">
      {{ visible3 ? 'Скрыть третий' : 'Показать третий' }}
    </button>
    <p v-if="visible3">Третий абзац текста</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      visible1: false,
      visible2: false,
      visible3: false
    }
  },
  methods: {
    toggle1() {
      this.visible1 = !this.visible1;
    },
    toggle2() {
      this.visible2 = !this.visible2;
    },
    toggle3() {
      this.visible3 = !this.visible3;
    }
  }
}
</script> 

<template>
  <div>
    <p v-if="isAdmin">!!!!!!!</p>
    <p v-else>???????</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isAdmin: false
    }
  }
}
</script> 

<template>
  <div>
    <p v-if="age < 18">подросток</p>
    <p v-else-if="age >= 19 && age <= 25">молодой человек</p>
    <p v-else-if="age > 26">мужчина</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      age: 25 
    }
  }
}
</script>

<template>
  <div>
    <button @click="hideAll">Скрыть все абзацы</button>
    
    <p v-if="visible1">Первый абзац текста</p>
    <p v-if="visible2">Второй абзац текста</p>
    <p v-if="visible3">Третий абзац текста</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      visible1: true,
      visible2: true,
      visible3: true
    }
  },
  methods: {
    hideAll() {
      this.visible1 = false;
      this.visible2 = false;
      this.visible3 = false;
    }
  }
}
</script>

<!-- ЦИКЛЫ -->

<template>
  <div>
    <div v-for="(item, index) in items" :key="index">
     {{ item }}
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [1, 2, 3, 4, 5]
    }
  }
}
</script>

<template>
  <div>
    <div v-for="(item, index) in items" :key="index">
     {{ item ** 2 }}
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [1, 2, 3, 4, 5]
    }
  }
}
</script>

<template>
  <div>
    <ul>
      <li v-for="(item, index) in items" :key="index">
        {{ item }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [1, 2, 3, 4, 5]
    }
  }
}
</script> 

<template>
  <div>
    <ul>
      <li v-for="(item, index) in arr" :key="index">
       {{ index }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      arr: ['x', 'y', 'z']
    }
  }
}
</script> 

<template>
  <div>
    <ul>
      <li v-for="(value, key) in users" :key="key">
        {{ value }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      users: {
        user1: '100$',
        user2: '200$',
        user3: '300$'
      }
    }
  }
}
</script> 

<template>
  <div>
    <div v-for="item in items" :key="item">
      <p>{{ item }}</p>
      <p class="divider"></p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [1, 2, 3]
    }
  }
}
</script> 

<template>
  <div>
    <ul>
      <template v-for="(item, index) in items" :key="index">
        <li>{{ item }}</li>
        <li class="divider"></li>
      </template>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [1, 2, 3]
    }
  }
}
</script> 


<template>
  <div>
    <ul>
      <li v-for="(item, index) in hrefs" :key="index">
        <a :href="item.href">{{ item.text }}</a>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      hrefs: [
        { href: '1.html', text: 'text1' },
        { href: '2.html', text: 'text2' },
        { href: '3.html', text: 'text3' }
      ]
    }
  }
}
</script> 

<template>
  <div>
    <p v-for="num in 30" :key="num">
      {{ num }}
    </p>
  </div>
</template>

<script>
export default {
}
</script> 

<template>
  <div>
    <p v-for="item in positiveItems" :key="item">
      {{ item }}
    </p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [1, -2, 3, -4, 5]
    }
  },
  computed: {
    positiveItems() {
      return this.items.filter(item => item > 0);
    }
  }
}
</script> 

<template>
  <div>
    <ul>
      <li v-for="product in products" :key="product.id">
        {{ product.name }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      products: [
        { id: 1, name: 'product1' },
        { id: 2, name: 'product2' },
        { id: 3, name: 'product3' }
      ]
    }
  }
}
</script> 

<template>
  <div>
    <button @click="addItem">Добавить пункт</button>
    
    <ul>
      <li v-for="(item, index) in items" :key="index">
        {{ item }}
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      items: ['пункт 1', 'пункт 2', 'пункт 3']
    }
  },
  methods: {
    addItem() {
      const newItem = `пункт ${this.items.length + 1}`;
      this.items.push(newItem);
    }
  }
}
</script> 

<!-- СТИЛИ -->

<template>
  <div class="container">
    <p>Первый абзац</p>
  </div>
</template>
<script>
export default {
  name: 'MyComponent'
}
</script>
<style>
p {
  color: palegreen;
  font-size: 18px;
  font-family: Arial, sans-serif;
  margin-bottom: 10px;
}
</style> 

<template>
  <div>
    <p :class="cssClasses">
      !!!!!!!!!
    </p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      cssClasses: 'active valid'
    }
  }
}
</script>
<style>
.active {
  color: green;
  font-weight: bold;
}
.valid {
  border: 2px solid green;
  padding: 10px;
  border-radius: 5px;
}
</style> 

<template>
  <div>
    <p :class="{ hidden }">
      !!!!!!!!
    </p>
    
    <button @click="hidden = !hidden">
      {{ hidden ? 'Показать' : 'Скрыть' }}
    </button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      hidden: true
    }
  }
}
</script>

<style>
.hidden {
  display: none;
}
</style> 

<template>
  <div>
    <p :class="classes">Текст</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      classes: {
        active: true,
        valid: false
      }
    }
  }
}
</script>
<style>
.active {
  color: #2196F3;
  text-decoration: underline;
}
.valid {
  background-color: #4CAF50;
  color: white;
  padding: 5px;
}
</style>

<template>
  <div>
    <p class="colored-paragraph">
      Погода ужас!
    </p>
  </div>
</template>

<script>
export default {
}
</script>

<style>
.colored-paragraph {
  color: green;
  background-color: yellow;
  padding: 10px;
  border-radius: 5px;
  font-size: 18px;
  font-weight: bold;
}
</style> 

<template>
  <div>
    <p class="bold-italic">
     !!!!!
    </p>
  </div>
</template>

<script>
export default {
}
</script>

<style>
.bold-italic {
  font-weight: bold;
  font-style: italic;
  font-size: 18px;
}
</style> 

<!-- ФОРМЫ -->

<template>
  <div>
    <input 
      type="text" 
      v-model="inputText" 
      placeholder="Введите текст"
    >
    <p>{{ inputText }}</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      inputText: ''
    }
  }
}
</script> 

<template>
  <div>
    <input 
      type="text" 
      v-model="inputText" 
      placeholder="Введите текст..."
    >
    <p>{{ inputText.toUpperCase() }}</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      inputText: ''
    }
  }
}
</script> 

<template>
  <div>
    <input 
      type="number" 
      v-model="number" 
      placeholder="Введите число"
    >
    <p>Квадрат: {{ number * number }}</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      number: 0
    }
  }
}
</script> 

<template>
  <div>
    <p>Результат: {{ res }}</p>
    <input v-model="num" type="number" placeholder="Введите число">
    <button @click="calc">work</button>
  </div>
</template>
<script>
export default {
  data() {
    return {
      num: 0,
      res: 0
    }
  },
  methods: {
    calc: function() {
      this.res = Math.sqrt(this.num);
    }
  }
}
</script> 


<template>
  <div>
    <textarea 
      v-model="text" 
      placeholder="Введите текст"
    ></textarea>
    <p>{{ text }}</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      text: ''
    }
  }
}
</script> 


<template>
  <div>
    <textarea v-model="text"></textarea>
    <button @click="splitWords">Получить слова</button>
    <ul>
      <li v-for="word in words" :key="word">{{ word }}</li>
    </ul>
  </div>
</template>
<script>
export default {
  data() {
    return {
      text: '',
      words: []
    }
  },
  methods: {
    splitWords() {
      this.words = this.text.trim().split(/\s+/);
    }
  }
}
</script> 


<template>
  <div>
    <label>
      <input type="checkbox" v-model="isChecked">
      !!!!!
    </label>
    <p v-if="isChecked">
      ??????
    </p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      isChecked: false
    }
  }
}
</script> 

<template>
  <div>
    <h3>????</h3>
    <label><input type="checkbox" value="Английский" v-model="langs"> Английский</label><br>
    <label><input type="checkbox" value="Испанский" v-model="langs"> Испанский</label><br>
    <label><input type="checkbox" value="Французский" v-model="langs"> Французский</label><br>
    <label><input type="checkbox" value="Немецкий" v-model="langs"> Немецкий</label><br>
    <p>Выбрано: {{ langs }}</p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      langs: []
    }
  }
}
</script> 


<template>
  <div>
    <h3>Какие языки вы знаете?</h3>
    <label><input type="checkbox" value="Английский" v-model="langs"> Английский</label><br>
    <label><input type="checkbox" value="Испанский" v-model="langs"> Испанский</label><br>
    <label><input type="checkbox" value="Французский" v-model="langs"> Французский</label><br>
    <label><input type="checkbox" value="Немецкий" v-model="langs"> Немецкий</label><br>
    <h4>Выбранные языки:</h4>
    <ul v-if="langs.length">
      <li v-for="lang in langs" :key="lang">{{ lang }}</li>
    </ul>
  </div>
</template>
<script>
export default {
  data() {
    return {
      langs: []
    }
  }
}
</script>

<template>
  <div>
    <table border="1" cellpadding="8" style="border-collapse: collapse;">
      <thead>
        <tr>
          <th>ID</th>
          <th>Имя</th>
          <th>Зарплата</th>
          <th>Возраст</th>
          <th>Действия</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="user in users" :key="user.id">
          <td>{{ user.id }}</td>
          <td>{{ user.name }}</td>
          <td>{{ user.salary }}</td>
          <td>{{ user.age }}</td>
          <td>
            <a href="#" @click.prevent="deleteUser(user.id)">Удалить</a>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
<script>
export default {
  data() {
    return {
      users: [
        {
          id: 1,
          name: 'name1',
          salary: 100,
          age: 30,
        },
        {
          id: 2,
          name: 'name2',
          salary: 200,
          age: 40,
        },
        {
          id: 3,
          name: 'name3',
          salary: 300,
          age: 50,
        },
      ],
    }
  },
  methods: {
    deleteUser(id) {
      this.users = this.users.filter(user => user.id !== id);
    }
  }
}
</script> 

<template>
  <div>
    <table border="1" cellpadding="8">
      <thead>
        <tr>
          <th>ID</th>
          <th>Имя</th>
          <th>Зарплата</th>
          <th>Возраст</th>
          <th>Редактировать</th>
          <th>Удалить</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="user in users" :key="user.id">
          <td>{{ user.id }}</td>
          <td>
            <span v-if="editId !== user.id">{{ user.name }}</span>
            <input v-else v-model="user.name" type="text">
          </td>
          <td>
            <span v-if="editId !== user.id">{{ user.salary }}</span>
            <input v-else v-model.number="user.salary" type="number">
          </td>
          <td>
            <span v-if="editId !== user.id">{{ user.age }}</span>
            <input v-else v-model.number="user.age" type="number">
          </td>
          <td>
            <a href="#" @click.prevent="editId = user.id" v-if="editId !== user.id">
              Редактировать
            </a>
            <a href="#" @click.prevent="editId = null" v-else>
              Сохранить
            </a>
          </td>
          <td>
            <a href="#" @click.prevent="deleteUser(user.id)" style="color: red">
              Удалить
            </a>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
<script>
export default {
  data() {
    return {
      users: [
        { id: 1, name: 'name1', salary: 100, age: 30 },
        { id: 2, name: 'name2', salary: 200, age: 40 },
        { id: 3, name: 'name3', salary: 300, age: 50 },
      ],
      editId: null
    }
  },
  methods: {
    deleteUser(id) {
      this.users = this.users.filter(user => user.id !== id);
    }
  }
}
</script> 

<!-- КОМПОНЕНТЫ -->
 