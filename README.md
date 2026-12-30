# Vue 3 组合式 API 待办事项

使用 Vue 3 组合式 API 实现的待办事项项目，通过 `todoHeader.vue`、`todoMain.vue` 和 `todoFooter.vue` 拆分界面，父组件统一管理任务和筛选状态。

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
- 父子组件通信和单向数据流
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
│   ├── todoHeader.vue   输入和新增任务
│   ├── todoMain.vue     列表展示、勾选和删除
│   └── todoFooter.vue   筛选、统计和清空
├── App.vue              任务数据和业务逻辑
├── main.js              项目入口
└── style.css            全局样式
```
