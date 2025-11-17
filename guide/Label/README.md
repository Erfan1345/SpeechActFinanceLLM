# Trend Detection and Labeling in Financial Markets

## 1. What is a Trend?  
In financial markets, a **trend** represents the **general direction of price movement** of an asset over a period of time.  
- **Uptrend (Bullish):** Higher highs (HH) and higher lows (HL).  
- **Downtrend (Bearish):** Lower highs (LH) and lower lows (LL).  
- **Sideways (Neutral):** No clear direction, price oscillates within a range.  

Formally:  

<img src="https://latex.codecogs.com/svg.latex?\text{Uptrend%20if%20}P_{t_k}>P_{t_{k-1}},\;Q_{t_k}>Q_{t_{k-1}}" />

<img src="https://latex.codecogs.com/svg.latex?\text{Downtrend%20if%20}P_{t_k}<P_{t_{k-1}},\;Q_{t_k}<Q_{t_{k-1}}" />

where \(P_{t_k}\) are peak values and \(Q_{t_k}\) are trough values at time \(t_k\).  

---

## 2. Perspectives on Trend  
There are multiple ways to **define and measure** a trend:  

### (a) **Peak & Trough (Price Structure)**  
Trend is determined by **sequential peaks and troughs**:  
- Higher highs & higher lows → Uptrend.  
- Lower highs & lower lows → Downtrend.  

### (b) **Indicator-based (Moving Averages)**  
Trend is derived from technical indicators such as moving averages:  

<img src="https://latex.codecogs.com/svg.latex?MA_n(t)=\frac{1}{n}\sum_{i=0}^{n-1}P_{t-i}" />

- Short-term vs long-term moving averages define short/long horizon trends.  

### (c) **Future-oriented Labeling**  
Instead of looking at past structures, trend can be defined **relative to future price movements**, which is useful for supervised learning tasks.  

---

## 3. Labeling Approaches  

We experiment with several approaches for assigning **trend labels** to each day:

### **3.1 End-point Comparison**  
Compare today’s price with price after \(n\) days:  

<img src="https://latex.codecogs.com/svg.latex?R_{t,n}=\frac{P_{t+n}-P_t}{P_t}" />

<img src="https://latex.codecogs.com/svg.latex?\text{Label}(t)=\begin{cases}1&R_{t,n}>\theta\\0&R_{t,n}<-\theta\\-1&|R_{t,n}|\leq\theta\end{cases}" />

where \(\theta\) is a threshold (e.g., 1%).  

---

### **3.2 Future Extremes (Risk/Reward)**  
Check maximum and minimum within the next \(n\) days:  

<img src="https://latex.codecogs.com/svg.latex?M_{t,n}=\max\{P_{t+1},\dots,P_{t+n}\},\;m_{t,n}=\min\{P_{t+1},\dots,P_{t+n}\}" />

<img src="https://latex.codecogs.com/svg.latex?\text{Label}(t)=\begin{cases}1&\frac{M_{t,n}-P_t}{P_t}>\theta\\0&\frac{m_{t,n}-P_t}{P_t}<-\theta\\-1&\text{otherwise}\end{cases}" />

---

### **3.3 Average Return in Horizon**  
Consider the mean return over the next \(n\) days:  

<img src="https://latex.codecogs.com/svg.latex?\bar{R}_{t,n}=\frac{1}{n}\sum_{i=1}^{n}\frac{P_{t+i}-P_{t+i-1}}{P_{t+i-1}}" />

<img src="https://latex.codecogs.com/svg.latex?\text{Label}(t)=\begin{cases}1&\bar{R}_{t,n}>0\\0&\bar{R}_{t,n}<0\end{cases}" />

---

### **3.4 Majority of Signs (Voting)**  
Count positive vs negative daily returns in the next \(n\) days:  

<img src="https://latex.codecogs.com/svg.latex?S_{t,n}=\sum_{i=1}^{n}\mathbf{1}\left(\frac{P_{t+i}-P_{t+i-1}}{P_{t+i-1}}>0\right)" />

<img src="https://latex.codecogs.com/svg.latex?\text{Label}(t)=\begin{cases}1&S_{t,n}>\frac{n}{2}\\0&S_{t,n}<\frac{n}{2}\\-1&\text{otherwise}\end{cases}" />

---

## 4. Example

## Peak and Trough Labeling with order=5

![Peak and Trough Labeling with order=5](images/labels_order5_20160301_20160721.png)


## Peak and Trough Labeling with order=7

![Peak and Trough Labeling with order=7](images/labels_order7_20160301_20160721.png)


## Peak and Trough Labeling with order=9

![Peak and Trough Labeling with order=9](images/labels_order9_20160301_20160721.png)


## Peak and Trough Labeling with order=13

![Peak and Trough Labeling with order=13](images/labels_order13_20160301_20160721.png)


## Peak and Trough Labeling with order=17

![Peak and Trough Labeling with order=17](images/labels_order17_20160301_20160721.png)


## Peak and Trough Labeling with order=21

![Peak and Trough Labeling with order=21](images/labels_order21_20160301_20160721.png)


## SMA Labeling with window = 5

![SMA Labeling with window = 5](images/sma_labels_w5_20160301_20160721.png)


## SMA Labeling with window = 11

![SMA Labeling with window = 11](images/sma_labels_w11_20160301_20160721.png)


## SMA Labeling with window = 21

![SMA Labeling with window = 21](images/sma_labels_w21_20160301_20160721.png)


## Min-Max Labeling (Strategy 1) (horizon = 5)

![Min-Max Labeling (Strategy 1) (horizon = 5)](images/strategy1_n5_20160301_20160721.png)


## Min-Max Labeling (Strategy 1) (horizon = 10)

![Min-Max Labeling (Strategy 1) (horizon = 10)](images/strategy1_n10_20160301_20160721.png)


## Min-Max Labeling (Strategy 1) (horizon = 20)

![Min-Max Labeling (Strategy 1) (horizon = 20)](images/strategy1_n20_20160301_20160721.png)


## Daily Returns Labeling(Strategy 2) (avg return, n = 5)

![Daily Returns Labeling(Strategy 2) (avg return, n = 5)](images/strategy2_n5_20160301_20160721.png)


## Daily Returns Labeling(Strategy 2) (avg return, n = 10)

![Daily Returns Labeling(Strategy 2) (avg return, n = 10)](images/strategy2_n10_20160301_20160721.png)


## Daily Returns Labeling(Strategy 2) (avg return, n = 20)

![Daily Returns Labeling(Strategy 2) (avg return, n = 20)](images/strategy2_n20_20160301_20160721.png)


## Simple Average Labeling(Strategy 3) (avg return, n = 5)

![Simple Average Labeling(Strategy 3) (avg return, n = 5)](images/strategy3_n5_20160301_20160721.png)


## Simple Average Labeling(Strategy 3) (avg return, n = 10)

![Simple Average Labeling(Strategy 3) (avg return, n = 10)](images/strategy3_n10_20160301_20160721.png)


## Simple Average Labeling(Strategy 3) (avg return, n = 20)

![Simple Average Labeling(Strategy 3) (avg return, n = 20)](images/strategy3_n20_20160301_20160721.png)


## Majority Voting Labeling(Strategy 4) (n = 5)

![Majority Voting Labeling(Strategy 4) (n = 5)](images/strategy4_n5_20160301_20160721.png)


## Majority Voting Labeling(Strategy 4) (n = 10)

![Majority Voting Labeling(Strategy 4) (n = 10)](images/strategy4_n10_20160301_20160721.png)


## Majority Voting Labeling(Strategy 4) (n = 20)

![Majority Voting Labeling(Strategy 4) (n = 20)](images/strategy4_n20_20160301_20160721.png)


## Navie Labeling(Strategy 4) (n = 5)

![Navie Labeling(Strategy 4) (n = 5)](images/strategy5_n5_20160301_20160721.png)


## Navie Labeling(Strategy 4) (n = 10)

![Navie Labeling(Strategy 4) (n = 10)](images/strategy5_n10_20160301_20160721.png)


## Navie Labeling(Strategy 4) (n = 20)

![Navie Labeling(Strategy 4) (n = 20)](images/strategy5_n20_20160301_20160721.png)
