# **JewAPI**

## API KEY
在使用我们的RestAPI服务前，您需要联系后端开发获得一个API KEY

## 设置请求(Making Request)

### Url
目前仅支持http请求，不支持https
* Sandbox : http://xxx.com/v1
* Production: http://xxx.com/v1
### 请求头(Request Header)
所有的API请求需要带一个jew-api-key 用来获取拿到使用JewAPI的授权。把Your_API_KEY替换成你自己的key，所有请求的Content-Type 应该为
application/json . Content-Type 的charset 默认设置为 UTF-8,不支持其他encoding
* jew-api-key: YOUR_API_KEY
* Content-Type: application/json
### 请求主体(Request Body)
所有的请求和响应都为JSON格式
### 响应的包裹(Envelope)
为了使每一个响应尽可能的被预测。每一个响应都含有两个KEY：meta和data

## Meta
Meta是用来解释响应的额外信息的。如果一切顺利，你只会看到一个code的key，value为200.如果出现问题，你会获得一个如下的响应：
<pre>
 {
   "meta": {
     "code": 401,
     "message": "Invalid API key.",
 	"details": [],
     "retryable": false
   },
   "data": {}
 }
</pre>


## DATA
Data是响应里的最重要的信息，在这里，你会找到你希望请求的数据。
以下是获得产品的例子 GET /Products
<pre>
 {
   "meta": {
     "code": 200
   },
   "data": {
     "products": [
       {
         ...
         ...
         ...
       }
     ]
   }
 }
</pre>
