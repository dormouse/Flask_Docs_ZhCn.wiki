Flask 0.9 文档改造
 * 加入 flask 和 werkzeug 目录
 * 修改 license.rst ，把  ../LICENSE 、 ../AUTHORS 和 ../artwork/LICENSE 的内容复制到 lincese.rst 之中。
 * 修改 conf.py ，手工指定版本号

<pre><code>
    import pkg_resources
    try:
        #release = pkg_resources.get_distribution('Flask').version
        #---------------------
        #add by dormouse.young
        release = '0.9'
        #---------------------
</code></pre>
