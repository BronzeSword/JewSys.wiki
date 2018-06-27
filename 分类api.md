### 获得所有分类 GET /v1/type/get <bt>

响应：
<pre>
 {
    "meta": {
        "code": 200
    },
    "data": {
        "types": [
            {
                "id": 1,
                "name": "手链",
                "img": "http:www.xxx.com/public/img/123.png",
                "sub_types": [
                    {
                        "id": 1,
                        "name": "小手链",
                        "img": "http:www.xxx.com/public/img/123.png"
                    },
                    {
                        "id": 2,
                        "name": "大手链",
                        "img": "http:www.xxx.com/public/img/123.png"
                    }
                ]
            }
        ]
    }
}
</pre>