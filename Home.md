# 搜云SaaS平台文档
## 业务接口定义文档
+ 企业登记&nbsp;[[Markdown](http://rap2.taobao.org:38080/export/markdown?id=124118&origin=http://rap2.taobao.org)]&nbsp;[[Docx](http://rap2.taobao.org:38080/export/docx?id=124118&origin=http://rap2.taobao.org)]
+ 产品登记
+ 资产登记
+ 中芯链
+ 投票项目
## 业务场景使用说明
+ 场景一.企业登记<br>
接口定义：http://rap2.taobao.org:38080/export/markdown?id=124118&origin=http://rap2.taobao.org<br>
A.企业信息上链<br>
第一步、调用”内容管理”->模版查询接口:”/content/template/query”，获取想要使用的企业信息展示模版，如果跳过这一步则系统自动使用默认模版。<br>
第二步、调用”企业登记”->信息提交接口:”/company/register/apply”，执行上链操作。<br>
第三步、调用”数据搜索”->企业详细信息搜索接口:”/search/company/detail”，查询企业登记信息和区块链hash值。<br>
第四步、调用”区块链”->上链信息查询接口:”/blockchain/address/query”,查询企业上链后的区块数据详情。
+ 场景二.产品登记<br>
接口定义：http://rap2.taobao.org:38080/export/markdown?id=252803&origin=http://rap2.taobao.org<br>
A.产品信息上链<br>
第一步、在“场景一.企业登记-A.企业信息上链”，完成后，查询获得企业登记id。<br>
第二步、调用”内容管理”->模版查询接口:”/content/template/query”，获取想要使用的产品信息展示模版，如果跳过这一步则系统自动使用默认模版。<br>
第三步、调用”产品登记”->信息提交接口:”/product/register/apply”，执行上链操作。<br>
第四步、调用”数据搜索”->企业详细信息搜索接口:”/search/product/detail”，查询产品登记信息和区块链hash值。<br>
第四步、调用”区块链”->上链信息查询接口:”/blockchain/address/query”,查询产品上链后的区块数据详情。<br>
+ 场景三.资产登记<br>
接口定义：http://rap2.taobao.org:38080/export/markdown?id=252804&origin=http://rap2.taobao.org<br>
A.资产信息上链<br>
第一步、在“场景二.产品登记-A.产品信息上链”，完成后，查询获得产品登记id。<br>
第二步、调用”内容管理”->模版查询接口:”/content/template/query”，获取想要使用的资产信息展示模版，如果跳过这一步则系统自动使用默认模版。<br>
第三步、调用”资产登记”->信息提交接口:”/asset/register/apply”，执行上链操作。<br>
第四步、调用”数据搜索”->企业详细信息搜索接口:”/search/asset/detail”，查询产品登记信息和区块链hash值。<br>
第四步、调用”区块链”->上链信息查询接口:”/blockchain/address/query”,查询产品上链后的	区块数据详情。<br>

