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
