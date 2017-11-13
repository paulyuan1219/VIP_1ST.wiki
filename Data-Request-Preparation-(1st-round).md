### 11/13/2017

Up to now, I have summarized all previous discussion as follows:
* 看看有没有其他流量大的入口 我们抓过来做，然后一步一步网上做
* 先做简单的，再慢慢复杂化
* 走通至少两个query："一叶子" and "朗琴手表"
* ranking is by Zhang Wei and Ma Geng. 我们要做的差异化
* 第一期搜索可能需要的数据，hive_bad.search_log_word_goods_info vipst_mobile.st_mob_app_search_goods
* 万雨用的query表
  * 搜索商品曝光点击信息表: hive_bad.search_log_word_goods_info
  * 商品指标表: vipst_mobile.st_mob_app_search_goods
* Ying给我share的表
  * [table 1](http://meta.vip.vip.com/m/vipdw.dw_log_app_activityinfo_ds1)
  * 所有表的前缀是: meta.vip.vip.com/m/ 后面跟表的名字
  * [vip深度学习平台信息](http://wiki.corp.vipshop.com/display/usdivision/Block+7+%3A+Deep+Learning+Workstations)
* 我给徐然写的要求初稿: 
  * [搜索算法前期调研](http://wiki.corp.vipshop.com/pages/viewpage.action?pageId=357925813)
* 徐然给我看的一个wiki
  * [LR模型V1版训练总结](http://wiki.corp.vipshop.com/pages/viewpage.action?pageId=342886068)
  * [搜索重构运维review](http://wiki.corp.vipshop.com/pages/viewpage.action?pageId=313429433) from samhand
* Li Ping在微信群里发给我的关于搜索算法的wiki
  * [Search3.0 排序以及算法相关](http://wiki.corp.vipshop.com/pages/viewpage.action?pageId=305037985)（有些细节不明白）
    * 词语相关打分(query score)是以下四种之和：
      1. 文本相关tfidf
      2. 权重是用户query词在一个商品的索引中不同属性的优先级，目前在solr中是合成一个字段来表示。
          * 优先级：search key, 品牌， 三级展示分类，商品名（先分词，再反转顺序），商品属性。每一个优先级有一个预设的权重
          * y=a/(b*x+c)
      3. 用户查询词如果是二个或者多个词语，那么这二个词语或者多个词语在索引字段里之间的位置距离分
      4. 用户Query词分词后，每个词语所属的录入分类的优先级，如果是多个词语，得分是之和。
    * 商品打分（静态）
      1. 商品本身质量分，这些项的分类都归一在0~1之间，然后每项都有权重，且这个权重是可以后台设置，目前都为1，权重的设置和我们的搜索目标相关，后期可以通过目标来学习设置权重。商品分都在ETL中进行离线运算的，算好后写入solr的商品静态分字段。
    * Rerank 
      1. 取top-3000, 采用优化NDCG，listwise-lambdamart
  * [search query planner](http://wiki.corp.vipshop.com/display/usdivision/search+query+planner)
  * [search-query-plan分词内部逻辑说明](http://wiki.corp.vipshop.com/pages/viewpage.action?pageId=124685213)


