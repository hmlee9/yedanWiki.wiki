### 门诊退费

POST /pricings/{id}/refund
  
### 住院退费

POST /hospitalized/{id}/refund

body
~~~~
[
  {
    id: 1,
    quantity: 2
  }
]
~~~~

### 住院日清单

GET /hospitalized/{id}/summary?from=&to=&noCal

from:起始日期；若为空，则默认为入院日期

to: 截止日期；若为空，则默认为出院日期

noCal: 0/1; 值为1，则不用计算total、reimburse、toPay

~~~~
{
  total: 40.00,
  reimburse: 10.00,
  toPay: 30.00,
  list: [
   {
      date: '2017-04-03',
      programs: [
       {
         id: 1, //医嘱id
         category: "药品", 
         name:"醋酸奥曲肽注射液", 
         frequency: '每天两次', 
         dosage:"注射剂", 
         spec:"1ml:0.1mg", 
         unit:"盒", 
         direction: '口服', 
         amount: '每次2.3g', 
         quantity:4,
         price: 10.00
       }
      ]
      total: 40.00
   }
  ]
}
~~~~


### 处方套餐列表

GET /sets

~~~~
[
      {
        id: 1,
        name: '套餐1', 
        programs: [
          {
            id:2, 
            category: "药品", 
            name:"醋酸奥曲肽注射液", 
            frequency: '每天两次', 
            dosage:"注射剂", 
            spec:"1ml:0.1mg", 
            unit:"盒", 
            direction: '口服', 
            amount: '每次2.3g', 
            quantity:4
          }
       ]
    }
]      
~~~~   
 
### 新建处方套餐

POST /sets

~~~~

      {
        name: '套餐1', 
        programs: [
          {
            id:2, 
            category: "药品", 
            name:"醋酸奥曲肽注射液", 
            frequency: '每天两次', 
            dosage:"注射剂", 
            spec:"1ml:0.1mg", 
            unit:"盒", 
            direction: '口服', 
            amount: '每次2.3g', 
            quantity:4
          }
       ]
    }
     
~~~~


### 修改套餐

POST /sets

~~~~

      {
        id: 1,
        name: '套餐1', 
        programs: [
          {
            id:2, 
            category: "药品", 
            name:"醋酸奥曲肽注射液", 
            frequency: '每天两次', 
            dosage:"注射剂", 
            spec:"1ml:0.1mg", 
            unit:"盒", 
            direction: '口服', 
            amount: '每次2.3g', 
            quantity:4
          }
       ]
    }
     
~~~~

### 删除套餐

POST /sets/{id}/delete


### 登录

系统给用户默认密码：123456

用户第一次登录，返回isFirst：true，前端强制用户修改密码

POST /login

body:
~~~~
{
   username: 'xxx',
   password: 'xxx'
}
~~~~

response:

登录成功
~~~~
{
  success: 1,
  isFirst: true/false
}
~~~~

登录失败

**一定要返回401**
~~~~
{
  success: 0,
  errorCode: 2, (code数字由后台决定）
  errorMsg: '用户名密码不匹配'
}
~~~~

### 登出

POST /logout


### 设置密码

POST /password

body:
~~~~
{
   oldPwd: 'xxxx',
   newPwd: 'xxxx'
}

如果是第一次登录时强制用户修改，则不需要oldPwd; 之后的密码修改需要验证oldPwd
~~~~


### POST请求出错的返回结果

~~~~
{
  success: 0,
  errorCode: 1,
  errorMsg: '信息不全'
}
~~~~

### POST请求成功的返回结果

~~~~
{
  success: 1
}
~~~~

### 住院号
GET /hospitalized/num

返回下一个可用的住院号
~~~~
{number: '12345'}
~~~~

### 住院床位列表
GET /hospitalized/beds?deptId=1&num=12345&name=ljf&status&page=1

过滤params

deptId: 科室id

num：住院号

name: 病人名字拼音首字母或者汉字全称

status: 病床使用状态 1 未使用；0  已使用;

page: 页数

**需要做分页处理，每次返回30个结果; 排序顺序：未使用的床位排在前面，然后按房间号、床位号排序**

~~~~
{
    count: 120, //总数
     list: [
           {
                 dept: '外科',
                 room: '101房',
                 bed: '1床',
                 bedId: 1,
                 status: 0, //若status为0，则应该有相对应的住院信息
                 number: '1234', //住院号
                 name: '病人姓名',
                 sex: '男',
                 hospitalizedId: 1, //住院记录id
                 insuranceType: '社会保险'
            },
            {
                 dept: '外科',
                 room: '101房',
                 bed: '2床',
                 bedId: 2,
                 status: 1
            }
     ]
~~~~

### 已出院病人列表
GET /hospitalized/out?deptId=1&num=12345&name=ljf&page=1

过滤params

deptId: 科室id

num：住院号

name: 病人名字拼音首字母或者汉字全称

page: 页数

**需要做分页处理，每次返回30个结果; 排序顺序：未使用的床位排在前面，然后按房间号、床位号排序**

~~~~
{
    count: 120, //总数
     list: [
           {
                 dept: '外科',
                 room: '101房',
                 bed: '1床',
                 bedId: 1,
                 date: '2017-03-20', //出院日期
                 number: '1234', //住院号
                 name: '病人姓名',
                 sex: '男',
                 hospitalizedId: 1, //住院记录id
                 insuranceType: '社会保险'
            },
            {
                 dept: '外科',
                 room: '101房',
                 bed: '2床',
                 bedId: 2,
                 date: '2017-03-18', //出院日期
                 number: '1234', //住院号
                 name: '病人姓名',
                 sex: '男',
                 hospitalizedId: 1, //住院记录id
                 insuranceType: '社会保险'
            }
     ]
~~~~

### 住院登记
POST /hospitalized/

后台需要自动分配一个住院号以及把当天的日期作为入院日期

必填项：name, insuranceTypeId, docId

~~~~
request
{
     name: '病人姓名',
     identity: '身份证号’,
     insuranceTypeId: 1, //社保 1；农合 2；自费 3
     insuranceId: '1234567', //社保卡号；农合卡号；
     sex: 1, //男 1 女 2
     age: {
          years: 24,
          months: 10,
          days: 12
      },
      tel: '18876768989',
      address: '住址',
      deptId: 1, //入院科室的id
      docId: 1, //主管医生的id
      typeId: 1, //入院类型： 1 门诊；2 急诊；3 其他科室转入；4其他医院转入
      diagnosis: '入院诊断',
      bedId: 1 //住院床位的id
}

~~~~

### 住院详情修改
POST /hospitalized/{id}

必填项：name, insuranceTypeId, docId

~~~~
request
{
     name: '病人姓名',
     identity: '身份证号’,
     insuranceTypeId: 1, //社保 1；农合 2；自费 3
     insuranceId: '1234567', //社保卡号；农合卡号；
     sex: 1, //男 1 女 2
     age: {
          years: 24,
          months: 10,
          days: 12
      },
      tel: '18876768989',
      address: '住址',
      deptId: 1, //入院科室的id
      docId: 1, //主管医生的id
      typeId: 1, //入院类型： 1 门诊；2 急诊；3 其他科室转入；4其他医院转入
      diagnosis: '入院诊断',
      bedId: 1 //住院床位的id
}

~~~~

### 住院病人列表(用病床列表接口, 设置 status=0)

GET /hospitalized/patients?deptId=1

~~~~
[
  {
      id: 1, //住院记录id，会用于查找该住院记录的详情，为该病人添加医嘱。id和num可能会不一样，医院到时候会给编号形式
      number: '12345',
      name: '病人姓名',
      room: '101房',
      bed: '1床',
      dept: '外科'
  }
]
    
~~~~

### 住院详情

GET /hospitalized/{id}

id为住院记录id
~~~~
{
     name: '病人姓名',
     insuranceType: '社会保险', 
     insuranceId: '1234567',
     identity: '身份证号',
     sex: '男', 
     age: {
          years: 24,
          months: 10,
          days: 12
      },
      region: '海口市',
      tel: '18876768989',
      address: '住址',
      date: '2016-12-12',
      room: '101房',
      bed: '1床',
      dept: '精神科',
      doctor: '主治医生',
      total: 20000,
      reimburse: 11000, //农合或者社保报销的金额
      toPay: 9000, //total - reimburse
      deposit: 10000, //押金总额
      balance: 1000 //押金余额,
      days: 3,
      instructions: [
         {
             programName: '注射用头孢呋辛钠',
             dosage: '粉针剂',
             spec: '1.25g',
             unit: '支',
             price: '18.50',
             quantity: 5,
             direction: '口服', //用法
             frequency: '每天一次', //使用频率
             amount: '2.5g' //每次用量,
             datetime: '2017-03-23 13:40'
             type: 1 // 1 临时医嘱（24小时内失效，即这条医嘱会在24小时候自动从后台删去）；2 长期医嘱（由护士手动来删除）
          }
     ],
     merged: [
        [
          {
             programName: '注射用头孢呋辛钠',
             dosage: '粉针剂',
             spec: '1.25g',
             unit: '支',
             price: '18.50',
             quantity: 5,
             direction: '口服', //用法
             frequency: '每天一次', //使用频率
             amount: '2.5g' //每次用量,
             datetime: '2017-03-23 13:40',
             type: 1 // 1 临时医嘱（24小时内失效，即这条医嘱会在24小时候自动从后台删去）；2 长期医嘱（由护士手动来删除）
          }
        ]
     ]
}
~~~~

### 缴纳住院押金

POST /hospitalized/{id}/deposit

id为住院记录id

~~~~
{ amount: 10000}
~~~~

### 住院押金缴纳历史

GET /hospitalized/{id}/deposits

id为住院记录id

~~~~
[
    { 
        date: '2016-12-12',
        amount: 10000,
        operator: '张xx' //收费员
    }
]
~~~~

### 添加医嘱

POST /hospitalized/{id}/instructions

id为住院记录id
~~~~
{
   instructions: [
      {
          programId: 1,
          category:"药品",
          quantity: 5,
          directionId: 1, //用法id
          frequencyId: 1, //使用频率id
          amount: '2.5g' //每次用量,
          type: 1 // 1 临时医嘱（24小时内失效，即这条医嘱会在24小时候自动从后台删去）；2 长期医嘱（由护士手动来删除）
      }
   ],
   merged: [
        [
          {
             programId: 1,
             category:"药品",
             quantity: 5,
             directionId: 1, //用法id
             frequencyId: 1, //使用频率id
             amount: '2.5g' //每次用量,
             type: 1 // 1 临时医嘱（24小时内失效，即这条医嘱会在24小时候自动从后台删去）；2 长期医嘱（由护士手动来删除）
          }
        ]
     ]
}
~~~~ 

### 出院

POST /hospitalized/{id}/out


### 出院列表

GET /hospitalized/out

~~~~
[
  {
        id: 1,
        name: 'xxx',
        dept: '内科',
        inDate: '住院日期',
        outDate: '出院日期',
        room: '病房号',
        bed: '病床号'
  }
]
    
~~~~

### 项目使用方法列表

GET /directions

~~~~
[
       {id: 1, name: '口服'},
       {id: 2, name: '外用'},
       {id: 3, name: '静脉滴注'},
       {id: 4, name: '静脉推注'},
       {id: 5, name: '皮下注射'},
       {id: 6, name: '肌肉注射'}
]
~~~~

### 项目使用频率列表

GET /frequencies

~~~~
[
       {id: 1, name: '每天一次'},
       {id: 2, name: '每天两次'},
       {id: 3, name: '每天三次'},
       {id: 4, name: '每6小时一次'},
       {id: 5, name: '每8小时一次'},
       {id: 6, name: '每12小时一次'}，
       {id: 7, name: '必要时'}
]
~~~~

### 缴纳住院押金

POST /hospitalized/deposit

~~~~
{ amount: 10000}
~~~~ 

### 科室列表

GET /depts

~~~~
[
     {
        id: 1,
        name:'妇科'
    },
   {
       id: 2,
        name:'外科'
    }
]
~~~~


### 通过科室查询医生列表

GET /docs?deptId=1

~~~~
[
     {
        id: 1,
        name:'陈清健'
    },
   {
       id: 2,
        name:'陈其加'
    }
]
~~~~

### 通过query查询医生列表

GET /docs?query=cjq

query针对医生的名字，可以是名字拼音首字母，也可以是汉字

如 query = cqj, 应该返回以下结果

**注：这个接口是为了实现autocomplete， 请尽量注重返回结果的效率**
**serial不是你数据库的id**
~~~~
[
     {
        name:'陈清健',
        dept: '外科',
        serial: '1234'
    },
   {
        name:'陈其加',
        dept: '外科',
        serial: '1234'
    }
]
~~~~

### 单个医生

GET /doc?serial=1234

根据编号来拿到具体某个医生
**编号不是你数据库的id**
~~~~
{
        name:'陈清健',
        dept: '外科',
        serial: '1234'
 }
~~~~

#### 搜索收费项目

GET /programs?query=tbf

 query是针对项目名称（programName), 可以是汉字，也可以是拼音字母首位

 如 tbf（头孢呋） 要返回以下结果

 同个项目，可以有不同的产品，规格也会不一样

项目有药品、医疗服务（包括护理、注射等等）、卫生材料三大类

*医疗服务和卫生材料具体的域暂时还不清楚，之后再确定*

*药品和材料只返回存量大于0的项目*

**注：这个接口是为了实现autocomplete， 请尽量注重返回结果的效率**

~~~~
[
    {
        id: 1,
        category: '药品',
        programName: '注射用头孢呋辛钠',
        productName: '雅基欣',
        dosage: '粉针剂',
        spec: '1.75g',
        unit: '支',
        price: '24.50',
        vendor: '海南灵康药业集团'
      },
      {
        id: 2,
        category: '药品',
        programName: '注射用头孢呋辛钠',
        productName: '悦康',
        dosage: '粉针剂',
        spec: '1.25g',
        unit: '支',
        price: '18.50',
        vendor: '广州白云山药业集团'
      }
]
~~~~



### 发票号

GET /receipt

每新建一个门诊收费，都会自动分配一个发票号

每个收费员每次都会领取一个范围内的发票 比如 00001 -- 00100，发票号都是连续的

系统应该判断这个收费员下一张发票号应该是什么，然后返回结果

*会有个管理系统记录每个收费员每次领了哪些发票*
~~~~
{receipt: '00001'}
~~~~

### 地区列表
GET /regions
~~~~
[
    {id: 1, name: '海口市}
]
~~~~

### 新的划价收费 **（此接口暂时作废，但是后面可能医院也会有这个要求，建议如果不影响其他逻辑的情况下保留或者注释掉）**

划价是指收费员根据医生的处方录入的处方信息，相对应的药品类别会反应到药库系统做出库处理。

创建新的划价是后台应该根据当前收费员自动分配一个receipt编号（即 GET /receipt 的结果），和当前日期。

POST /pricing

~~~~
{
      visitType: 1, //普通 1； 急诊 2
      patient: {
        region: 1, //地区编号
        insuranceType: 1, //社会保险' 1；农合参保 2；自费 3
        insuranceId: '1234567', //社保卡号；农合卡号；
        name: '老王', //患者姓名
        sex: 1, //男 1 女 2
        age: {
          years: 24,
          months: 10,
          days: 12
        },
      },
      doctor: { //必填serial和name中一项
        serial: '1234',
        name: '陈医生'
      },
     programs: [
           {id: 1, category:"药品", quantity: 1},
           {id: 2, category:"药品", quantity: 1}
     ]
}
~~~~

### 某个划价详情

GET /pricing/{id}
~~~~
{
      receipt: '12334',
      date: '2016-12-07',
      visitType: '普通', 
      patient: {
        region: '海口市',
        insuranceType: '社保', 
        insuranceId: '1234567',
        name: '老王',
        sex: '男', 
        age: {
          years: 24,
          months: 10,
          days: 12
        },
      },
      doctor: {
        serial: '1234',
        name: '陈医生',
        dept: '外科'
      },
      programs: [
        {
          id: 1, //program id
          category: '药品',
          programName: '注射用头孢呋辛钠',
          productName: '雅基欣',
          dosage: '粉针剂',
          spec: '1.75g',
          unit: '支',
          price: 24.50,
          vendor: '海南灵康药业集团',
          quantity: 3
        },
        {
          id: 2, //program id
          category: '药品',
          programName: '注射用头孢呋辛钠',
          productName: '悦康',
          dosage: '粉针剂',
          spec: '1.25g',
          unit: '支',
          price: 18.50,
          vendor: '广州白云山药业集团',
          quantity: 5
        }
      ],
      total: 50.50,
      reimburse: 30.50, //农合或者社保报销的金额
      toPay: 20 //total - reimburse
    }
~~~~

### 拿到某个划价的金额

POST /pricings/{id}/getPrice

~~~~

body: (如果医生开电子处方时没有填写药品、漏写或者填错，则收费员会根据其手写处方来输入。后台需要把这个数组取代电子处方里面的数组）
[
      {programId: 1, category:"药品", quantity: 5},
      {programId: 2, category:"药品", quantity: 5},
      {programId: 3, category:"药品", quantity: 5}
]


response:
{
   total: 100, //总价
   reimburse: 50, //报销价格
   toPay: 50 //实际要支付价格
}   

~~~~

### 确定某个划价

POST /pricings/{id}/confirm

确定划价之后（即收费员已经收到病人的钱并打印出单子让他去取药），数据库里扣除相对应药品的数量


### 当天划价列表

GET /pricings?isDone=true

isDone: 为true，则返回已经完成的划价列表，否则返回未完成的划价列表（即医生已经开处方但收费员未确认的）

~~~~
[
      {id: 1, patient: '老李', visitType: 1},
      {id: 2, patient: '老王', visitType: 2},
      {id: 3, patient: '老吴', visitType: 1},
      {id: 4, patient: '小刚', visitType: 1},
      {id: 5, patient: '小梅', visitType: 2}
 ]
~~~~

### 今日药品出库记录(建议用户去admin查）

GET /medicine/out?type=1&page=1

type: 1 通过门诊处方出库; 2 通过住院医嘱出库

排序：最近出库的排在前面

只列出今日出库的记录

每页30条记录
~~~~
{
count: 100,
list: [
      {
           patient: '老李', 
           num: '12345' , //门诊编号或者住院编号，
           medicine: [
               {
                    programName: '注射用头孢呋辛钠',
                    productName: '悦康',
                    dosage: '粉针剂',
                    spec: '1.25g',
                    unit: '支,
                    quantity: 10
               }
        }
    ]
}
~~~~

### 药品列表(建议用户去admin查)

GET /medicine?type=1&page=1

type: 0 自费药；1 甲类；2 乙类；9 基本药物

每页30条记录

这个列表应从新农合的药品目录下载[BI002]

~~~~
{
     count: 1000,
     list: [
               {
                   id: 1,
                    programName: '注射用头孢呋辛钠',
                    productName: '悦康',
                    dosage: '粉针剂',
                    spec: '1.25g',
                    unit: '支,
                    vendor: '广州白云山药业集团'
                    stock: 100 //存量
               }
       ]
}
~~~~

### 药品进库

POST /medicine/in

POST的是相对应药品新增加的数量

~~~~
[
     {id: 1, quantity: 200} ,
     {id: 2, quantity: 100}    
]
~~~~


### 今日材料出库记录（建议用户去 admin查)

GET /material/out?type=1&page=1

type: 1 通过门诊处方出库; 2 通过住院医嘱出库

排序：最近出库的排在前面

只列出今日出库的记录

每页30条记录
~~~~
{
count: 100,
list: [
      {
           patient: '老李', 
           num: '12345' , //门诊编号或者住院编号，
           medicine: [
               {
                    programName: '注射用头孢呋辛钠',
                    productName: '悦康',
                    dosage: '粉针剂',
                    spec: '1.25g',
                    unit: '支,
                    quantity: 10
               }
        }
    ]
}
~~~~


