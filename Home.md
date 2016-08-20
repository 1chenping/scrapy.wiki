# scrapy特征

# 通过命令行创建scrapy项目
scrapy startproject projectname

# scrapy元素
items
  定义了爬虫数据结构

`class TutorialItem(scrapy.Item):
    # define the fields for your item here like:
    # name = scrapy.Field()
	title = scrapy.Field()
    link = scrapy.Field()
    desc = scrapy.Field()`

pipelines
  数据处理
 `class TutorialPipeline(object):
    def process_item(self, item, spider):
		#TODO do something
        return item
`
spiders
  数据抓取规则
 `class DmozSpider(Spider):
  name = "dmoz"
  allowed_domains = ["dmoz.org"]
  start_urls = [
    "http://www.dmoz.org/Computers/Programming/Languages/Python/Books/",
    "http://www.dmoz.org/Computers/Programming/Languages/Python/Resources/"
  ]
  def parse(self, response):
    filename = response.url.split("/")[-2]

    open(filename, 'wb').write(response.body)`

