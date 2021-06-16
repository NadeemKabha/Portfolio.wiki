
The method ‘get_daily_data’ has the following prototype:
where:
• tickers_list – is a list of strings containing stock tickers. For instance [‘GOOG’, ‘MSFT’, ‘AAPL’] for google, Microsoft, and apple.
• start_date – a date object from the datetime built-in module. Stands for the first date of the query. For example date(2018, 12, 31)
• end_date – a date object from the datetime built-in module. Stands for the last date of the query. For example date(2019, 12, 31)
• return value – returns a data frame which is a type of a table, where each row is a single date, and each column stands for a company. Values are quotes for adjusted end of day prices.
• Return type - pandas.DataFrame, more on that in links below.
BUT HOW DO I GET DATA, AND WHAT IS AN API?
API
You must get stock market data online (where else would you get?). For that, we use an API (application programming interface), which in our case, means using a python library, that someone else wrote for us. This library knows how to access a certain web server and make requests for data. If the server is nice, it then returns data to us for processing.
So how do I get data?
There are many APIs from which you can get data (specific tools listed below). Basically:
1. You choose one
2. You import it
3. You call the relevant function of the module
4. You wait (wait time can vary from few seconds to several minutes, depending on the server,
your internet connection, and the amount of requested data.)
5. The function returns you the data.
I list here two modules which I think might be convenient for this task. You may use others, in accordance with the import limitations stated above.
• pandas-datareader – This is a well-documented, and heavily used module which allows access to several API’s. Example on how to read data from the alpha-vantage API: example. Note that
  
def get_daily_data(self, tickers_list: List[str], start_date: date, end_date: date = date.today()) ->
pandas.DataFrame:
     
the documentation doesn’t state yahoo finance formally as an option, however, it works. Here
is example using yahoo finance: example (just remove the session argument in line 8).
• yfinance – Not as well documented, simple.
• There are other alternatives, if you prefer another one follow above instructions regarding
additional imports.
Words of caution:
• There are many vendors of stock market data. Most of them will not give it for free.
• If you try any provider other than yahoo finance you must, register for an API_KEY which is like a password to access the API. If you use a provider which requires an API_KEY you must hardcode the key so that the testing system can access the data. Thus, we strongly suggest
the use of the free yahoo finance to avoid potential problems.
• Additionally, some providers will give you very limited data for free (eg. Quandl), while others
will severely limit you. For instance, alpha-vantage allows you to only query one stock each time, and up to 5 per minute.
You need:
• You need a provider which allows you to query at least 25 tickers in two minutes for this task.
• Again, use of yahoo finance is suggested due to simplicity and as it is free. REQUIRED VALIDATION:
● The course staff will not try deliberately to make your code fail. All input will make sense and won’t contain errors.
● However, in real life errors do occur. In our case potential issues may arise due to problematic internet connection, or missing data in the server.
● If any of the following occurs:
○ You request data from the server and receive any exception
○ You request data and receive a response, but the data contains null values (nan) if you’re using the pandas dataframe.
You must raise a ValueError exception. The testing code will catch it and give you up to 5 attempts with different tickers before failing you.
STOCK MARKET BASICS
• In the stock market many companies are traded. Each company has its own stock.
• Each company’s stock has a different price. This price changes a lot for many reasons.
• I have a certain amount of money that I wish to invest, from here on we call it capital.
• I can divide the capital in many ways and buy different amounts of each stock. We will call
each such choice to divide the capital a portfolio.
⃗
• From here on portfolios are denoted as vectors 𝑏𝑡 where each element represents the fraction
of capital invested in a stock. The index 𝑡 will stand for time, i.e. in which day was this portfolio
        
used. Since portfolios contain capital fractions as elements, they must be summable to one,
⃗
i.e.: ∑𝑗(𝑏𝑡)𝑗 = 1.
• We define the vector 𝑥𝑡 as: (𝑥𝑡)𝑗 = 𝑝𝑟𝑖𝑐𝑒 𝑜𝑓 𝑠𝑡𝑜𝑐𝑘 𝑗 𝑎𝑡 𝑡𝑖𝑚𝑒 𝑡 . 𝑝𝑟𝑖𝑐𝑒 𝑜𝑓 𝑠𝑡𝑜𝑐𝑘 𝑗 𝑎𝑡 𝑡𝑖𝑚𝑒 𝑡−1
• We define the wealth (how much money we have at day 𝑇) as: 𝑇
 From here on we assume 𝑆0 = 1. • Examples:
⃗⃗
𝑆𝑇 (𝑏) = 𝑆0 ∏ 𝑏𝑡 ⋅ 𝑥𝑡
𝑡=1
o I have vectors of prices for some stocks at days 0 and 1 (adjusted closing prices): 𝑝0 = (𝑝0,1, 𝑝0,2, 𝑝0,3) = (100,200,300)
𝑝1 = (𝑝1,1, 𝑝1,2, 𝑝1,3) = (80,260,300)
The first stock lost 20% of its value, the second gained 30%, and the third didn’t
move.
o Thus, we get:
𝑥1 = (𝑝1,1 , 𝑝1,2 , 𝑝1,3) = (0.8,1.3,1) 𝑝0,1 𝑝0,2 𝑝0,3
o Let us assume we bought stocks using the following division of capital: 20%, 20%, 60% for the first, second and third stocks respectively. Then:
⃗
𝑏 = (0.2,0.2,0.6)
o Our wealth at the end of the first day will be: ⃗
𝑆1 = 𝑆0 ∗ 𝑏1 ⋅ 𝑥1 = 1.02 ∗ 𝑆0
Thus, after one day we’re richer by 2%.
UNIVERSAL PORTFOLIO ALGORITHM:
The universal portfolio algorithm (invented by Cover at 1991), allows you to calculate the preferable portfolio given a set of previous stocks prices. The portfolio for the next time period is as follows:
  What it means:
⃗
𝑏𝑡+1 =
⃗𝜔 ⃗𝜔 ∑𝜔∈Ω𝑏 𝑆𝑡(𝑏 )
⃗𝜔 ∑𝜔∈Ω𝑆𝑡(𝑏 )
 1. Cover decided to do the following; given a set of possible stocks, find all possible portfolios (how many are there?). Denote the set of possible portfolios by Ω.
⃗𝜔
2. Now for each of these portfolios 𝑏 (𝜔 is not a power, just an upper index to distinguish from
time), compute the wealth assuming this portfolio was used for all days up to day 𝑡.
3. Compute the above expression to decide on the portfolio for next day.
4. The algorithm is initialized (at the first day) with the portfolio divided equally between all
stocks. Two issues:
1. If we allow to buy half a stock (which cover allowed in his model), we have an infinite number of possible portfolios. In your implementation, you will allow “jumps” of 1 between holdings
𝑎
on each stock, where 𝑎 is an integer argument of the function, described later.

2. The time complexity of the suggested solution is NP-hard, as it is exponential in the number of stocks (Can you tell why?). Therefore, trying to solve it for many stocks, will take very long, meaning FOREVER. I solved it for 5 stocks which took several minutes. There are more efficient solutions, but they are beyond our scope.
EXPONENTIAL GRADIENT
The exponential gradient algorithm (also known as multiplicative updates), has a simpler update rule:
  ⃗
(𝑏𝑡+1)𝑗 =
⃗
𝑏𝑡 ⋅ 𝑥𝑡
𝜂(𝑥𝑡)𝑗 (𝑏𝑡)𝑗 exp(⃗ )
 𝜂(𝑥 ) ⃗𝑡𝑘
∑𝑘(𝑏𝑡)𝑘 exp ( ⃗ ) 𝑏𝑡 ⋅ 𝑥𝑡
 In the above:
• 𝜂 is a constant parameter called the learning rate which will be an argument of the function.
• Noe that 𝜂 is a function of 𝑥, this is just a multiplication between the constant 𝜂 and the 𝑗-th
element of the vector 𝑥𝑡.
• Hint: This expression is not as complicated to compute as it seems.
• This algorithm is much more efficient (why?), and can solve in several minutes for 100 stocks
with ease.
• In the first day divide the portfolio equally between all stocks.
