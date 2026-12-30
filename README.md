# Vue 3 组件化待办事项

使用 Vue 3 组件化方式实现的待办事项项目，通过 `HeaderCom.vue`、`MainCom.vue` 和 `FooterCom.vue` 三个组件组织页面，帮助理解组件拆分和父子组件通信。

## 功能

- 新增待办事项，并校验空内容
- 切换任务的已完成和待完成状态
- 删除单个任务
- 按全部、已完成、待完成筛选任务
- 统计任务总数和待完成数量
- 清空全部任务

## 技术点

- Vue 3 组合式 API
- `ref`、`computed`、`defineProps`、`defineEmits`
- 组件化开发和父子组件通信
- 响应式布局

## 运行项目

```sh
npm install
npm run dev
```

### 构建项目

```sh
npm run build
```

## 目录结构

```text
src/
├── components/
│   ├── HeaderCom.vue    输入和新增任务
│   ├── MainCom.vue      列表展示、勾选和删除
│   └── FooterCom.vue    筛选、统计和清空
├── App.vue              任务数据和业务逻辑
├── main.js              项目入口
└── style.css            全局样式
```
