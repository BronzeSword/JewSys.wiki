## 获得所有商品 GET /v1/product/get <bt>
### 请求
#### 参数
<pre>
keyword 可缺省 string 关键字
orderby 可缺省 string  按哪个排序,值只能取price或 updated_at
sort    可缺省 string  排序方式 值只能取asc 正序或desc倒序
limit   可缺省 int  一次请求多少条记录。缺省则返回所有
sub_type_id 可缺省 int 子類型的id名

next_token string  可缺省 缺省为第一页。有值为下一頁。

</pre>
#### 示例
<pre>
{
	"keyword": "手",
	"orderby": "price",
	"sort": "asc",
        "limit" : 4,
}
</pre>

### 响应
#### 参数
<table>
<tr><th>参数</th><th>format</th><th>description</th>
<tr>
<td>next_token</td><td>string</td><td>如为null，表示已经列完所有记录。如有值，请保存到前端，下次发送请求时带上以继续拿没返回的数据</td>
<td>price</td><td>decimal</td><td>小数点2为的商品价格</td>
<td>price_text</td><td>string</td><td>前端显示的价格文字</td>

</tr>
</table>
<pre>
 {
    "meta": {
        "code": 200
    },
    "data": {
        "next_token": "1",
        "products": [
            {
                "id": 1,
                "name": "产品名字",
                "img": "http:www.xxx.com/public/img/123.png",
                "price": 22.04,
                "price_text":"￥22.04"
            },
            {
                "id": 2,
                "name": "头套",
                "img": "http:www.xxx.com/public/img/123.png",
                "price": 120.00,
                "price_text":"￥120.00"

            }
        ]
    }
}
</pre>

## 获得單個商品 GET /v1/product/get/:id
### 响应
#### 参数
<pre>
 {
    "meta": {
        "code": 200
    },
    "data": {
        "sliders": [
            {
                "name": "圖片標題",
                "img": "www.123.com/123.png"
            },
            {
                "name": "圖片標題",
                "img": "www.123.com/123.png"
            }
        ],
        "name": "產品名字",
        "code": "產品編號",
        "price": "產品價格",
        "description": "產品描述"
    }
}
</pre>
