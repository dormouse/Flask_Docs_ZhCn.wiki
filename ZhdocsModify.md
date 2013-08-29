Flask 0.10 文档改造
 * 加入 flask 和 werkzeug 目录
 * 修改 license.rst ，把  ../LICENSE 、 ../AUTHORS 和 ../artwork/LICENSE 的内容复制到 lincese.rst 之中。
 * 修改 changelog.rst，把 ../CHANGES 的内容复制到 changelog.rst 之中。
 * 修改 conf.py ，手工指定版本号

<pre><code>
    import pkg_resources
    try:
        #release = pkg_resources.get_distribution('Flask').version
        #---------------------
        #add by dormouse.young
        release = '0.10'
        #---------------------
</code></pre>

 * 添加 .gitignore

<pre><code>
    _build
    work
    *.pyc
    flask/*.pyc
    werkzeug/*.pyc
</code></pre>

快速下载安装 flask 及所有依赖库
<pre><code>
    mkdir FlaskDocPrj
    cd FlaskDocPrj/
    virtualenv venv
    . venv/bin/activate
    pip install Flask
</code></pre>