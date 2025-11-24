<template>
  <div class="container">
    <h1>本周待办事项</h1>
    <ul class="goods-list">
      <li class="goods-item" v-for="(goods, index) in goodsList" :key="index">
        {{ goods }}
        <div>
          <button class="editbut" @click="editGoods(index)">编辑</button>
          <button @click="deleteGoods(index)">删除</button>
        </div>
      </li>
    </ul>
    <div class="add-form">
      <input type="text" v-model="newGoods" :placeholder="editingIndex===-1?'请输入待办事项':'请修改待办事项'" autofocus>
      <button class="addbut" @click="editingIndex===-1? addGoods():saveGoods()">{{ editingIndex===-1?'添加':'保存' }}</button>
      <button class="clearbut" @click="cleargoods">清空所有</button>
    </div>

  </div>
</template>

<script>
export default {
  data() {
    return {
      newGoods: "",
      goodsList: ["去图书馆学习","上羽毛球课","会议室开会"],
      editingIndex:-1,
    };
  },
  methods: {
    addGoods() {
      if (this.newGoods.trim() === "") return;
      this.goodsList.push(this.newGoods);
      this.newGoods = "";
    },
    deleteGoods(index) {
      this.goodsList.splice(index, 1);
      if(this.editingIndex===index){
        this.editingIndex=-1;
        this.newGoods="";
      }
    },
    cleargoods(){
      this.goodsList=[]
    },
    editGoods(index){
      this.newGoods=this.goodsList[index];
      this.editingIndex=index;
    },
    saveGoods(){
      if(this.newGoods.trim()==="")return;
      this.goodsList[this.editingIndex]=this.newGoods;
      this.newGoods="";
      this.editingIndex=-1;
    },
  },
};
</script>

<style>
.container {
  width: 600px;
  margin: 50px auto;
  background-color: #F5F5F5;
  padding: 50px;
  border-radius: 10px;
}
.add-form {
  margin-bottom: 20px;
}
.editbut{
  background-color: #28A745;
}
input {
  padding: 8px;
  width: 510px;
  height: 25px;
  border: 2px solid #027BFF;
  border-radius: 8px;
  margin-bottom: 9px;
}
button {
  padding: 8px 15px;
  margin-left: 5px;
  background-color: #DC3545;
  color: white;
}
.addbut{
  background-color: #027BFF;
}
.clearbut{
  background-color: #6C757D;
}
.goods-list {
  list-style: none;
  padding: 0;
}
.goods-item {
  margin-bottom: 10px;
  padding-left: 5px;
  padding-right: 5px;
  display: flex;
  justify-content: space-between;
  background-color: #F8F9FA;
  height: 50px;
  border-radius: 8px;
  align-items: center;
}
</style>
