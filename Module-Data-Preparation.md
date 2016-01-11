This module contain functions that retrieve and store data, the source from which to retrieve the data can be one or many of following:

1 stock quote web site e.g. [新浪行情] (http://finance.sina.com.cn/realstock/)

2 stock quote web api, e.g. [todo]

3 local data files of popular stock quote app, e.g. 通达信


Data retrieved and stored are of three types, the first type is basic information (基本资料）, including but not limited stock code, name of the stock, 上市日期 etc. The second type is called quote data (行情数据), which include the open price, close price, high price and low price of each day's trading; The third type is called financial data, including 流通盘, 每股收益 etc. 

--- 

Data APIs

* **array getStockCodes()**                    得到所有股票的代码，放到返回的数组中
* **string getStockNameByCode()**              根据股票代码获得股票名称
* **array getQuoteByCode()**                   根据给定的代码获得该股票的开、高、低、收价格和成交量，结果放在数组中
* **array getHistoryQuoteByCode()**            根据给定的代码和日期，获得该股票该日期的开、高、低、收价格和成交量，结果放在数组中

---

Data Storage

There are two options for how to store data retrieved, option 1 is to use redis which is a in-memory nosql database with high performance, the other option is store data into files (csv) and load into in-memory arrays for data manipulation and model calculation.

The following are based on option 2

Name and format of each data files

* **basicInfo.csv** 这个文件保存所有股票的基本信息
* **finance.csv** 这个文件保存所有股票的财务信息
* **quote.sh000001.csv** 这个文件保存上海市场代码为600001的股票的历史行情数据

