1.导入selenium:

&emsp;`from selenium import webdriver`

2.连接浏览器驱动(需要下载浏览器驱动:[Chrome驱动下载地址](https://sites.google.com/a/chromium.org/chromedriver/downloads))

&emsp;`driver = webdriver.Chrome()`

3.获取网页

&emsp;`driver.get('http://baidu.com/')`

执行上面的代码后会发现浏览器打开之后就关闭了，若要设置浏览器不关闭：
```
# 不自动关闭浏览器
option = webdriver.ChromeOptions()
option.add_experimental_option("detach", True)

# 将option作为参数添加到Chrome中
driver = webdriver.Chrome(chrome_options=option)
```