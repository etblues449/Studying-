# Episode 2: Forecasting Techniques — Predicting the Future with Data

**Series:** The Management Accounting Podcast  
**Episode:** 02 of 14  
**Topic:** Time series analysis, moving averages, linear regression, index numbers, expected values  
**Runtime:** ~25 minutes

---

**ALEX:** Welcome back. Episode 2. Last time we talked about understanding your costs — how they behave, how to classify them. Today we're asking a different question: how do you see into the future?

**JORDAN:** Which sounds like something a fortune teller does. But actually, it's statistics.

**ALEX:** It's statistics, yes. And specifically, it's about using patterns from the past to make informed predictions about the future. This is what every major company does. Netflix forecasts how many subscribers they'll have next quarter. Walmart forecasts how much inventory to stock before Christmas. Airlines forecast demand on every route months in advance.

**JORDAN:** And management accountants do the same thing — forecast costs and revenues so that budgets are grounded in data, not guesswork.

**ALEX:** Today's unit covers four main forecasting tools: time series analysis, linear regression, index numbers, and expected values. Let's walk through each one.

**JORDAN:** Starting with **time series analysis**. A time series is simply a set of figures recorded over time — monthly sales for the past three years, quarterly production costs, weekly website traffic. The idea is that past patterns tend to repeat, and we can use them to project forward.

**ALEX:** A time series has several components. The **trend** is the underlying long-term direction — generally up, generally down, or flat. Think of the steady growth in streaming subscribers over the past decade. That's a trend.

**JORDAN:** Then there are **seasonal variations** — regular, predictable swings that happen within the year. Ice cream sales spike in summer. Toy sales spike in November and December. Tax software sales peak in January. These are seasonal.

**ALEX:** There's also **cyclical variation** — which is linked to the broader economic cycle. In a recession, consumer spending falls. In a boom, it rises. Cyclical variation operates over longer, less predictable timeframes than seasonal.

**JORDAN:** And finally **random variation** — the stuff you can't predict. A pandemic. A viral social media moment. A factory fire. These are one-off events that distort the data but shouldn't be extrapolated into your forecast.

**ALEX:** The model we use ties these together: **Time Series = Trend + Seasonal Variation**, or in the multiplicative model, Trend × Seasonal Variation. The additive model treats seasonal variation as an absolute amount added to the trend. The multiplicative model treats it as a percentage.

**JORDAN:** So how do you calculate the trend? The main method is **moving averages**. You average consecutive groups of data points, and this smooths out the peaks and troughs so the underlying direction becomes visible.

**ALEX:** If sales data has a quarterly seasonal pattern, you calculate a three-month or four-quarter moving average. Each average is placed at the midpoint of its group, and the resulting series is your trend.

**JORDAN:** Let me make this concrete. Say you run an online fashion retailer — think ASOS or Boohoo. Your monthly sales naturally spike before summer and before Christmas. If you just looked at your raw monthly numbers, you'd see wild swings and might think your business is chaotic.

**ALEX:** But calculate a 12-month moving average, and suddenly you see a clear upward trend. Your business is growing. The swings are just seasonal. That's enormously reassuring — and useful for planning inventory, staffing, marketing spend.

**JORDAN:** Once you've separated out the trend using moving averages, you can calculate the seasonal variation: actual minus trend. Then you can use the trend line projected forward, add your seasonal variation back in, and get a forecast.

**ALEX:** There's one wrinkle with even-numbered periods. If you're calculating a four-quarter moving average, the midpoint falls between two quarters, not on a quarter. So you need a **centred moving average** — you average two consecutive moving averages to bring the trend figure back to an actual quarter.

**JORDAN:** It sounds fiddly but it's a mechanical process once you see it. The key insight is that you're essentially deseasonalising the data to reveal what's really going on.

**ALEX:** Now let's talk about **linear regression**. This is a more mathematical approach to finding relationships between variables. The equation is: **y = a + bx**, where y is the dependent variable — say, total cost — and x is the independent variable — say, units produced.

**JORDAN:** The constant 'a' represents the fixed cost — where the line crosses the y-axis when x is zero. The coefficient 'b' is the variable cost per unit — how much y increases for each one-unit increase in x.

**ALEX:** So if a factory has the regression equation y = 50,000 + 8x, and you want to forecast cost for 30,000 units: y = 50,000 + (8 × 30,000) = £290,000.

**JORDAN:** You can also use linear regression for forecasting sales over time. In that case, x is the time period — quarter 1, quarter 2, and so on. y is the sales volume or revenue. The equation gives you a trend line you can project forward.

**ALEX:** You can use the high-low method from Chapter 1 to calculate 'a' and 'b' when you have two data points. Or you'll be given the equation directly and just asked to substitute values.

**JORDAN:** The key limitation of linear regression — and indeed all extrapolation — is that you're assuming current trends continue. That's often a reasonable assumption for the near future. But the further you extrapolate, the less reliable it becomes.

**ALEX:** Classic case: Blockbuster. If you'd run linear regression on their revenue through 2005, you'd have projected continued growth. But they couldn't predict Netflix. The past trend stopped being relevant almost overnight.

**JORDAN:** Which is why forecasting needs human judgement alongside the statistics. Numbers are the input, not the whole answer.

**ALEX:** Let's move on to **index numbers**. An index number is a way of measuring how a value has changed relative to a base period. You set the base period at 100, and then each subsequent period's figure is expressed as a ratio of that base.

**JORDAN:** The formula is: Index = (Current period figure ÷ Base period figure) × 100. So if your sales were £500,000 in your base year and £600,000 now, your sales index is 120 — meaning sales are 20% higher than the base year.

**ALEX:** The most famous index is the Consumer Price Index, or CPI — which measures inflation. The Bank of England targets 2% inflation. When CPI hits 10%, it's headline news because everyone's costs are rising 10% relative to the base year.

**JORDAN:** For businesses, index numbers are super useful in two ways. First, you can inflate costs to future values — multiply the cost by the future index divided by the current index. This tells you what something will cost in the future if prices rise at a projected rate.

**ALEX:** Second, you can deflate costs to compare them in real terms. If your sales grew from £500,000 to £600,000 but inflation over the same period was 25%, your real sales actually fell in purchasing power terms.

**JORDAN:** This is crucial for performance measurement. If a CEO says "we grew revenues 15%!" but inflation was 20%... they actually lost ground in real terms.

**ALEX:** Formula for deflation: Deflated cost = Actual cost × (Base index ÷ Current index). For inflation: Inflated cost = Actual cost × (Future index ÷ Current index).

**JORDAN:** And there's a combined version for comparing costs across time periods to a base: take the actual cost, multiply by the base period index, divide by the index of the period the cost occurred. This gives you the cost restated in base period prices.

**ALEX:** The limitations of index numbers are worth knowing too. The basket of items in the index might not match your business's cost mix. The base period might be unrepresentative. Weightings within the index might not match how you spend. Always understand what an index is actually measuring before you use it.

**JORDAN:** Now let's talk about dealing with **uncertainty in forecasting**. Because all forecasts are wrong — the question is by how much and in what direction.

**ALEX:** Two tools for this: sensitivity analysis and expected values.

**JORDAN:** **Sensitivity analysis** asks: how much would a key variable have to change before our decision flips? If we're launching a new product and profit depends on selling 2,000 units, sensitivity analysis might show that profit turns negative if sales fall below 1,600 units — a 20% drop. That tells managers how much cushion they have.

**ALEX:** The formula: Sensitivity = (Profit ÷ Variable being tested) × 100. If profit is £1,000 and sales volume contributes £5,000 to that profit, a 20% drop in volume would eliminate profit entirely — sensitivity is 20%.

**JORDAN:** What sensitivity analysis doesn't tell you is the probability of that change occurring. That's where **expected values** come in.

**ALEX:** An **expected value** is a probability-weighted average outcome. You list the possible outcomes, assign a probability to each, multiply outcome by probability, and sum them up. Formula: EV = Σ(probability × outcome).

**JORDAN:** Example: you're deciding whether to launch a new product line. Three scenarios — high demand (probability 30%, profit £50,000), medium demand (probability 50%, profit £20,000), low demand (probability 20%, loss £10,000).

**ALEX:** EV = (0.3 × £50,000) + (0.5 × £20,000) + (0.2 × -£10,000) = £15,000 + £10,000 - £2,000 = £23,000. On average, you'd expect £23,000 profit. If that beats the alternatives, go for it.

**JORDAN:** But expected value has limits. It's a long-run average — if you only make this decision once, you might get the £50,000 outcome or the -£10,000 outcome. The expected value of £23,000 might not materialise. And probabilities are estimates — garbage in, garbage out.

**ALEX:** Real companies use this constantly though. Pharmaceutical companies run expected value analyses on drug pipelines all the time. A drug with a 10% chance of making £5 billion has an EV of £500 million. Is that worth the R&D cost? That's the call.

**JORDAN:** Insurance companies literally price their products using expected value. Your premium equals the expected value of your claims, plus their profit margin. They're betting on the average across millions of policyholders.

**ALEX:** Let's put all of this together in one scenario. You're the management accountant for a craft brewery. Your sales have been growing but with clear seasonal variation — summer peak, winter trough. You're trying to forecast sales for next year to plan production capacity and ingredients purchasing.

**JORDAN:** Step one: time series analysis. You take three years of monthly sales data and calculate a 12-month moving average to get your trend. Let's say the trend shows 5% annual growth.

**ALEX:** Step two: you calculate the seasonal variation for each month — how much above or below trend each month typically is. July might be +25% above trend. January might be -15% below.

**JORDAN:** Step three: you project the trend forward using linear regression — or just extend the moving average trend line manually. Then apply your seasonal variations to get monthly forecasts.

**ALEX:** Step four: you use index numbers to adjust for expected input cost inflation. If barley prices are forecast to rise by 8% next year based on commodity price indices, you inflate your material cost forecasts accordingly.

**JORDAN:** Step five: sensitivity analysis. You model what happens if actual sales are 10% below forecast — can you still cover fixed costs? What if barley costs rise 15% instead of 8%?

**ALEX:** Step six: you present the expected value across scenarios — best case, base case, worst case — with probabilities attached. Management can then make an informed decision about capacity investment.

**JORDAN:** That's forecasting done properly. Not "I reckon next year will be better." But a structured, data-driven, uncertainty-aware projection.

**ALEX:** Key takeaways. One: time series has four components — trend, seasonal variation, cyclical variation, random variation. Two: moving averages smooth data to reveal the trend. Three: linear regression gives you a mathematical equation linking two variables. Four: index numbers measure change over time and can be used to inflate or deflate values. Five: sensitivity analysis tests the robustness of decisions. Six: expected values weight outcomes by probability for a long-run average forecast.

**JORDAN:** Coming up in Episode 3: budgetary control systems. We'll look at how organisations actually turn these forecasts into formal budgets, coordinate across departments, and set up systems to control performance. It's the architecture that holds a whole organisation together financially.

**ALEX:** See you there.

---

*End of Episode 2*
