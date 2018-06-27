### 获得所有分类 GET /api/type/get <bt>

响应：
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