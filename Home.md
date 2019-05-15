# Jserver接口文档

## 获取视频源地址

### 请求接口

> 请求方式：get

> 请求路径：
<pre>
/crack/
</pre>

> 请求参数：
>> url:[ %{color:red} 必填% ] 视频播放页链接

> 备注：
>> 支持站点
>>> 爱奇艺WEB端
>>> 优酷WEB端

### 返回格式

> 获取成功
<pre><code class="JavaScript">
{
    "msg": "succeed",
    "code": 200,
    "data": {
        "list": [
            {
                "byte_size": 1423220,  // 字节大小
                "start_msec": 0,  // 片段的播放起点时间(毫秒)
                "duration": 69,  // 片长(秒)
                "url": "http://iqiyi.com/video/play",  // 视频播放源地址
            }, 
        ],
    }
}
</code></pre>

> 获取失败
<pre><code class="JavaScript">
{
    "code": 400,
    "msg": "*************", //错误的说明信息
    "data": {}
}
</code></pre>