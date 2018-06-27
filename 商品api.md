## 获得所有商品 GET /api/type/get <bt>
### 请求
#### 参数
<pre>
keyword 可缺省 关键字
orderby 可缺省 按哪个排序,值只能取price或 updated_at
sort    可缺省 排序方式 值只能取asc 正序或desc倒序

</pre>
#### 示例
<pre>
{
	"keyword": "手",
	"orderby": "price",
	"sort": "asc"
}
</pre>

### 响应
<pre>
 {
    "meta": {
        "code": 200
    },
    "data": {
        "types": [
            {
                "name": "手链",
                "img": "http:www.xxx.com/public/img/123.png",
                "sub_types": [
                    {
                        "name": "小手链",
                        "img": "http:www.xxx.com/public/img/123.png"
                    },
                    {
                        "name": "大手链",
                        "img": "http:www.xxx.com/public/img/123.png"
                    }
                ]
            }
        ]
    }
}
</pre>