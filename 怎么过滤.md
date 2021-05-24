## 前端权限的概念
> 大家都清楚，前端在权限层面能做一些事情，但真正对权限进行把关的是后端。例如一个软件系统，前端在不写一行权限代码的情况下。当用户进入某个他无权访问的页面时；后端是可以判断他越权访问并拒绝返回数据的。由此可见前端即使不做什么整个系统也是可以正常运行的，很显然这样应用的体验很不好；另外一个很重要的原因就是前端做的权限校验都是可以被本地数据造假越权通过。那么前端就不做权限处理了吗？答案是否定的。前端如果能判断某用户越权访问页面时，就不要让他进入那张页面。或者进入后再弹出无权访问的信息提示，但是这样体验很差。最优方案是直接关闭那些页面的入口，只让他看到他只能访问的页面。即使他通过输入路径恶意访问导航！最后只会将它带到默认页面或404页面


***

&nbsp;&nbsp;&nbsp;&nbsp;目前前端权限控制大抵的流程是：接收后台返回的权限数据，然后将数据注入到应用中；整个应用于是开始对页面的展现内容以及导航逻辑进行控制，从而达到权限控制的目的

***

### 本项目权责设计
&nbsp;&nbsp;&nbsp;&nbsp;由menuId标识页面路由，前端需纳入权限控制的路由数据格式大致为

```
{
    path: "",
    name: "Home",
    meta: {
      affix: true,
      menuId: 3001,
      title: "首页"
    },
    component: () => import(/* webpackChunkName: "yourComponent" */ "yourComponent.vue")
  },
  {
    path: "about",
    name: "About",
    meta: {
      title: "关于"
    },
    component: () =>
      import(/* webpackChunkName: "yourComponent" */ "yourComponent.vue"),
    children: [
      {
        path: "resources",
        name: "Resources",
        meta: {
          menuId: 3002,
          title: "详情"
        },
        component: () =>
          import(
            /* webpackChunkName: "yourComponent" */ "yourComponent.vue"
          )
      },
      {
        path: "responsibility",
        name: "Responsibility",
        meta: {
          menuId: 3000,
          title: "职能"
        },
        component: () =>
          import(
            /* webpackChunkName: "yourComponent" */ "yourComponent.vue"
          )
      }
    ]
}
```

后端返回的数据格式为
```
{
    levelId: 1,
    menuId: 3000,
    menuName: "一级菜单",
    menuParentId: 0,
    icon: "permissions",
    authority: [
      {
        responsibilityName: "新增权限",
        responsibilityId: 1,
        resource: [
          {
            id: 1614005,
            name: "新增",
            type: "buttons"
          }
        ]
      }
    ],
    children: [
      {
        levelId: 2,
        menuId: 3001,
        menuName: "二级菜单 2-1",
        menuParentId: 3000,
        hidden: false,
        authority: [
          {
            responsibilityName: "新增权限",
            responsibilityId: 1,
            resource: [
              {
                id: 1614005,
                name: "新增",
                type: "buttons"
              }
            ]
          }
        ]
      },
      {
        levelId: 2,
        menuId: 3002,
        menuName: "二级菜单 2-2",
        menuParentId: 3000,
        hidden: false,
        authority: [
          {
            responsibilityName: "修改权限",
            responsibilityId: 10,
            resource: [
              {
                id: 1614006,
                name: "修改",
                type: "buttons"
              }
            ]
          },
          {
            responsibilityName: "混合权限",
            responsibilityId: 100,
            resource: [
              {
                id: 1614005,
                name: "新增",
                type: "buttons"
              },
              {
                id: 1614006,
                name: "修改",
                type: "buttons"
              },
              {
                id: 1614007,
                name: "导出",
                type: "buttons"
              }
            ]
          }
        ]
      }
    ]
  },

  {
    levelId: 1,
    menuId: 4000,
    menuName: "权限管理",
    menuParentId: 0,
    icon: "permissions",
    children: [
      {
        levelId: 2,
        menuId: 4001,
        menuName: "权限管理 2-1",
        menuParentId: 4000,
        authority: [
          {
            responsibilityName: "新增权限",
            responsibilityId: 1,
            resource: [
              {
                id: 1614005,
                name: "新增",
                type: "buttons"
              }
            ]
          }
        ]
      },
      {
        levelId: 2,
        menuId: 4002,
        menuName: "权限管理 2-2",
        menuParentId: 4000,
        hidden: false,
        authority: [
          {
            responsibilityName: "修改权限",
            responsibilityId: 10,
            resource: [
              {
                id: 1614006,
                name: "修改",
                type: "buttons"
              }
            ]
          },
          {
            responsibilityName: "混合权限",
            responsibilityId: 100,
            resource: [
              {
                id: 1614005,
                name: "新增",
                type: "buttons"
              },
              {
                id: 1614006,
                name: "修改",
                type: "buttons"
              },
              {
                id: 1614007,
                name: "导出",
                type: "buttons"
              }
            ]
          }
        ]
      }
    ]
 }
```

看到这两数据大家都应该明白要怎么做了（~~头发有问题，就像这棵树😂~~）；说白了根据返回的数据去过滤前端出应该展示的路由组件。当前项目中笔者取两者叶子结点交集过滤的策略，前端路由配置树最深叶子结点id不存在交集中便不会添加到前端路由当中；同时设置过滤后数据的authority。这里采用map保存映射关系的小技巧，看官如有更好的技巧。请不吝赐教😊
