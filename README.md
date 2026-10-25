# 农产品自主供销小程序--论文

> 🎓 **计算机毕业设计 · 农产品自主供销小程序--论文**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/37.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>农产品自主供销小程序--论文</h1>
<h2>项目概述</h2>
<p>本项目为“农产品自主供销小程序”，旨在构建一个连接农户与消费者的垂直电商平台，解决传统农产品流通环节多、信息不对称及溯源难的问题。系统采用前后端分离架构，后端基于 Spring Boot 框架结合 MyBatis-Plus 实现高效数据交互，前端包含微信小程序用户端与管理后台 Web 端。核心功能涵盖农产品展示、分类管理、在线下单、购物车结算、订单物流追踪、资讯发布及用户互动评论等。适用人群包括种植农户（作为供应方）、普通消费者（作为需求方）以及平台管理员。通过数字化手段提升农产品供销效率，保障交易透明性与便捷性。</p>
<h2>技术架构</h2>
<h3>1. 总体架构设计</h3>
<p>系统采用经典的 B/S 架构与移动端混合开发模式，分为表现层、业务逻辑层、持久层和数据存储层。</p>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h3>2. 后端技术选型</h3>
<ul>
<li><strong>核心框架</strong>：采用 Spring Boot 作为基础开发框架，利用其自动配置特性简化开发流程。依赖模块包括 <code>spring-core</code>, <code>spring-context</code>, <code>spring-web</code>, <code>spring-webmvc</code> 等，确保 RESTful API 的高效响应。</li>
<li><strong>持久层框架</strong>：使用 MyBatis-Plus 作为 ORM 框架，继承自 MyBatis，提供通用的 CRUD 操作接口，减少样板代码，提高开发效率。</li>
<li><strong>数据库连接池</strong>：集成 Druid 数据库连接池，具备强大的监控和扩展能力，能够实时查看 SQL 执行性能，优化数据库访问稳定性。</li>
<li><strong>事务管理</strong>：通过 <code>spring-tx</code> 和 <code>spring-aop</code> 实现声明式事务管理，保证订单创建、库存扣减等关键业务的数据一致性。</li>
</ul>
<h3>3. 前端技术栈</h3>
<ul>
<li><strong>管理后台</strong>：基于 Vue.js 构建，路由映射包括 <code>/nongchanpin</code> (农产品), <code>/news</code> (资讯), <code>/orders/:status</code> (订单) 等，实现模块化页面渲染。</li>
<li><strong>用户端</strong>：微信小程序端，支持首页浏览、商品详情、购物车、个人中心等功能，通过 HTTP 请求与后端 Controller 进行数据交互。</li>
</ul>
<h3>4. 控制器层级结构</h3>
<p>后端 Controller 层清晰划分了业务边界，主要包含：</p>
<ul>
<li><code>NongchanpinController</code>: 处理农产品核心业务。</li>
<li><code>OrdersController</code>: 管理订单生命周期。</li>
<li><code>UserController</code> (隐含在路由中): 处理用户注册登录及个人中心。</li>
<li><code>FileController</code>: 负责图片等非结构化数据的上传与管理。</li>
<li><code>ConfigController</code>: 管理系统全局配置参数。</li>
</ul>
<h2>功能模块</h2>
<p>根据源码路由与截图功能列表，系统功能划分为以下两大板块：</p>
<h3>1. 微信小程序用户端</h3>
<p>面向普通消费者及农户，提供便捷的移动购物体验。</p>
<ul>
<li><p><strong>账号与安全体系</strong></p>
</li>
<li><p><strong>注册与登录</strong>：支持手机号或微信授权快速注册登录。</p>
</li>
<li><p><strong>密码找回</strong>：提供忘记密码重置功能。</p>
</li>
<li><p><strong>个人信息管理</strong>：编辑头像、昵称、联系方式等基础资料。</p>
</li>
<li><p><strong>账户充值</strong>：集成支付确认页 (<code>payconfirm</code>)，支持余额充值以用于后续消费。</p>
</li>
<li><p><strong>农产品交易核心</strong></p>
</li>
<li><p><strong>首页浏览</strong>：展示轮播图、推荐农产品及最新咨询信息。</p>
</li>
<li><p><strong>商品检索与详情</strong>：按分类筛选农产品，查看产品图文详情、价格及农户信息。</p>
</li>
<li><p><strong>购物车管理</strong>：添加、删除商品，修改数量，计算总价。</p>
</li>
<li><p><strong>订单流程</strong>：</p>
</li>
<li><p><strong>确认订单</strong>：选择收货地址、核对商品信息、提交订单。</p>
</li>
<li><p><strong>我的订单</strong>：查看待付款、待发货、待收货、已完成及已取消的订单列表。</p>
</li>
<li><p><strong>物流追踪</strong>：查看特定订单的物流状态详情 (<code>logistics</code>)。</p>
</li>
<li><p><strong>收藏功能</strong>：将感兴趣的农产品加入“我的收藏”列表，便于再次访问。</p>
</li>
<li><p><strong>内容与互动社区</strong></p>
</li>
<li><p><strong>资讯阅读</strong>：浏览农业相关新闻及科普文章 (<code>zixunxinxi</code>)。</p>
</li>
<li><p><strong>评论互动</strong>：在农产品详情页发表评价 (<code>discussnongchanpin</code>)，查看其他用户评论。</p>
</li>
<li><p><strong>咨询回复</strong>：查看针对具体问题的官方或农户回复 (<code>zixunhuifu</code>)。</p>
</li>
<li><p><strong>地址管理</strong></p>
</li>
<li><p><strong>收货地址维护</strong>：新增、编辑、删除收货地址，设置默认地址。</p>
</li>
<li><p><strong>地址详情查看</strong>：查看已保存地址的完整信息。</p>
</li>
</ul>
<h3>2. 后台管理端 (Web Admin)</h3>
<p>面向平台管理员，提供全量数据管理与业务审核功能。</p>
<ul>
<li><p><strong>系统基础管理</strong></p>
</li>
<li><p><strong>登录页</strong>：管理员身份验证入口。</p>
</li>
<li><p><strong>后台首页</strong>：数据概览面板，展示关键业务指标。</p>
</li>
<li><p><strong>系统配置</strong>：管理网站名称、Logo、公告等全局参数 (<code>config</code>)。</p>
</li>
<li><p><strong>用户与角色管理</strong></p>
</li>
<li><p><strong>用户管理</strong>：查看注册用户列表，管理用户状态、重置密码、查看用户详情 (<code>yonghu</code>)。</p>
</li>
<li><p><strong>农户管理</strong>：专门管理入驻平台的农户信息，包括资质审核、基本信息维护 (<code>nonghu</code>)。</p>
</li>
<li><p><strong>商品与内容管理</strong></p>
</li>
<li><p><strong>农产品管理</strong>：增删改查农产品信息，上架下架控制，库存管理 (<code>nongchanpin</code>)。</p>
</li>
<li><p><strong>产品分类</strong>：定义和维护农产品的类目结构，如蔬菜、水果、禽蛋等 (<code>chanpinfenlei</code>)。</p>
</li>
<li><p><strong>农产品评论</strong>：审核和管理用户对农产品的评论内容，支持删除违规言论 (<code>discussnongchanpin</code>)。</p>
</li>
<li><p><strong>资讯管理</strong>：发布、编辑和删除农业新闻及政策资讯 (<code>news</code>, <code>zixunxinxi</code>)。</p>
</li>
<li><p><strong>咨询回复</strong>：管理用户提交的咨询问题及其对应的回复记录 (<code>zixunhuifu</code>)。</p>
</li>
<li><p><strong>交易与订单管理</strong></p>
</li>
<li><p><strong>订单管理</strong>：查看所有订单状态，支持按状态筛选 (<code>/orders/:status</code>)，处理退款申请，更新物流信息。</p>
</li>
<li><p><strong>收藏管理</strong>：查看用户的收藏记录，辅助数据分析 (<code>storeup</code>)。</p>
</li>
</ul>
<h2>用户角色与权限</h2>
<p>系统主要涉及三类角色，权限划分如下：</p>
<table>
<thead>
<tr>
<th align="left">角色</th>
<th align="left">权限描述</th>
<th align="left">主要操作范围</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>超级管理员</strong></td>
<td align="left">拥有系统最高权限，可访问所有后台路由。</td>
<td align="left">用户/农户管理、农产品全生命周期管理、订单处理、资讯发布、系统配置、评论审核。</td>
</tr>
<tr>
<td align="left"><strong>普通用户</strong></td>
<td align="left">仅拥有小程序端前台权限，无后台访问资格。</td>
<td align="left">浏览商品、下单购买、支付、评论、收藏、管理个人地址、查看订单物流、修改个人信息。</td>
</tr>
<tr>
<td align="left"><strong>农户</strong></td>
<td align="left">特殊类型的用户，可能在小程序端有特定的发布入口（依据现有截图，农户主要在后台被管理，若存在独立农户端需进一步确认，此处基于现有信息，农户作为被管理对象存在于后台，或作为普通用户的一种身份标识）。</td>
<td align="left"><em>注：根据现有截图，未明确显示独立的“农户工作台”界面，农户信息主要由管理员在后台 <code>/nonghu</code> 路由下维护。若农户需自主发布，可能复用普通用户部分功能或通过特定接口，但文档严格基于现有可见功能，故暂不编造独立农户端功能。</em></td>
</tr>
</tbody></table>
<h2>项目特色与创新点</h2>
<ol>
<li><p><strong>供销一体化闭环</strong>：
   项目不仅实现了传统的电商购物流程（浏览-加购-下单-支付），还整合了“资讯”与“咨询回复”模块。这种设计使得平台不仅是交易场所，也是农业信息传播和问题解决的社区，增强了用户粘性。</p>
</li>
<li><p><strong>精细化的订单状态管理</strong>：
   后台路由 <code>/orders/:status</code> 表明系统对订单状态进行了严格的枚举和隔离管理。前端提供了详细的物流追踪 (<code>logistics</code>) 和订单列表视图，提升了交易过程的透明度和用户体验。</p>
</li>
<li><p><strong>双端协同的技术架构</strong>：
   采用 Vue + Spring Boot 的前后端分离架构，同时适配微信小程序这一高并发、轻量级的终端。MyBatis-Plus 的使用极大地简化了复杂关联查询（如商品与分类、订单与用户）的开发成本，提高了系统的可维护性。</p>
</li>
<li><p><strong>完善的反馈机制</strong>：
   集成了 <code>discussnongchanpin</code> (评论) 和 <code>zixunhuifu</code> (咨询回复) 两个维度的反馈通道。前者用于公开的商品质量评价，后者用于私有的售前售后咨询，构建了完整的信任体系。</p>
</li>
</ol>
<h2>部署环境</h2>
<p>为确保系统正常运行，需准备以下软件环境：</p>
<ol>
<li><strong>后端运行环境</strong>：</li>
</ol>
<ul>
<li><strong>JDK</strong>: Java Development Kit 8 或更高版本（推荐 JDK 8/11，兼容 Spring Boot 主流版本）。</li>
<li><strong>Maven</strong>: 用于项目依赖管理和构建打包。</li>
<li><strong>MySQL</strong>: 5.7 或 8.0 版本，用于数据存储。需初始化相关表结构（用户、产品、订单等）。</li>
<li><strong>Redis</strong> (可选但推荐): 虽然依赖列表中未显式列出 Redis starter，但在典型的 Spring Boot 项目中常用于缓存会话或热点数据。若未引入则忽略，仅依赖 MySQL。<em>基于提供的依赖列表，未包含 redis，故暂不强制要求。</em></li>
</ul>
<ol start="2">
<li><strong>前端运行环境</strong>：</li>
</ol>
<ul>
<li><strong>Node.js</strong>: LTS 版本（建议 v14+），用于编译 Vue 项目和运行 npm 包管理器。</li>
<li><strong>Yarn/Npm</strong>: 包管理工具。</li>
<li><strong>Vue CLI</strong>: 用于构建管理后台静态资源。</li>
</ul>
<ol start="3">
<li><strong>移动端开发工具</strong>：</li>
</ol>
<ul>
<li><strong>微信开发者工具</strong>: 用于调试、预览和上传微信小程序代码。</li>
</ul>
<ol start="4">
<li><strong>服务器环境</strong>：</li>
</ol>
<ul>
<li><strong>Linux/CentOS</strong>: 推荐用于生产环境部署。</li>
<li><strong>Nginx</strong>: 用于反向代理，托管前端静态文件并转发 API 请求至后端 Tomcat/Spring Boot 内置容器。</li>
</ul>
<h2>五、技术特性</h2>
<ul>
<li>前后端集成部署，前端资源打包至后端 static 目录</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>前台用户端</h3>
<h4>前台首页框架</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="前台首页框架"></a></p>
<h3>微信小程序用户端</h3>
<div>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="小程序-登录"></a><figcaption>小程序-登录</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="小程序-个人信息"></a><figcaption>小程序-个人信息</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="小程序-购物车"></a><figcaption>小程序-购物车</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="小程序-农产品"></a><figcaption>小程序-农产品</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="小程序-农产品详情"></a><figcaption>小程序-农产品详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="小程序-确认订单"></a><figcaption>小程序-确认订单</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="小程序-收货地址"></a><figcaption>小程序-收货地址</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="小程序-收货地址详情"></a><figcaption>小程序-收货地址详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/11.jpg" alt="小程序-首页"></a><figcaption>小程序-首页</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/12.jpg" alt="小程序-忘记密码"></a><figcaption>小程序-忘记密码</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/13.jpg" alt="小程序-我的"></a><figcaption>小程序-我的</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/14.jpg" alt="小程序-我的订单"></a><figcaption>小程序-我的订单</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/15.jpg" alt="小程序-我的订单logistics"></a><figcaption>小程序-我的订单logistics</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/16.jpg" alt="小程序-我的收藏列表"></a><figcaption>小程序-我的收藏列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/17.jpg" alt="小程序-账户充值payconfirm"></a><figcaption>小程序-账户充值payconfirm</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/18.jpg" alt="小程序-注册"></a><figcaption>小程序-注册</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/19.jpg" alt="小程序-咨询回复列表"></a><figcaption>小程序-咨询回复列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/20.jpg" alt="小程序-咨询回复详情"></a><figcaption>小程序-咨询回复详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/21.jpg" alt="小程序-咨询信息列表"></a><figcaption>小程序-咨询信息列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/22.jpg" alt="小程序-咨询信息详情"></a><figcaption>小程序-咨询信息详情</figcaption></figure>
</div>
<h3>微信小程序管理端</h3>
<div>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/23.jpg" alt="小程序-管理端-产品分类列表"></a><figcaption>小程序-管理端-产品分类列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/24.jpg" alt="小程序-管理端-农产品资讯列表"></a><figcaption>小程序-管理端-农产品资讯列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/25.jpg" alt="小程序-管理端-农户列表"></a><figcaption>小程序-管理端-农户列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/26.jpg" alt="小程序-管理端-农户详情"></a><figcaption>小程序-管理端-农户详情</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/27.jpg" alt="小程序-管理端-用户列表"></a><figcaption>小程序-管理端-用户列表</figcaption></figure>
<figure><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/28.jpg" alt="小程序-管理端-用户详情"></a><figcaption>小程序-管理端-用户详情</figcaption></figure>
</div>
<h3>后台管理端</h3>
<h4>后台-产品分类</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/29.jpg" alt="后台-产品分类"></a></p>
<h4>后台-登录页</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/30.jpg" alt="后台-登录页"></a></p>
<h4>后台-农产品</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/31.jpg" alt="后台-农产品"></a></p>
<h4>后台-农产品评论</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/32.jpg" alt="后台-农产品评论"></a></p>
<h4>后台-农产品资讯</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/33.jpg" alt="后台-农产品资讯"></a></p>
<h4>后台-农户</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/34.jpg" alt="后台-农户"></a></p>
<h4>后台首页</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/35.jpg" alt="后台首页"></a></p>
<h4>后台-咨询信息</h4>
<p><a href="https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github" title="查看完整源码"><img src="images/36.jpg" alt="后台-咨询信息"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 农产品自主供销小程序--论文 |
| 运行截图 | 本文 36 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github](https://geekcode.top/archives/%E5%86%9C%E4%BA%A7%E5%93%81%E8%87%AA%E4%B8%BB%E4%BE%9B%E9%94%80%E5%B0%8F%E7%A8%8B%E5%BA%8F-%E8%AE%BA%E6%96%87?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
