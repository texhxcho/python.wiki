Welcome to the python wiki!

[강의PDF](https://elicestatic2.azureedge.net/api/file/17ae94a1d10943eb8e307d82911cdd50?sv=2017-04-17&sr=b&rscc=public%2C+max-age%3D10800&rscd=inline%3B+filename%3D%22Python%25EC%259D%2584%2520%25ED%2599%259C%25EC%259A%25A9%25ED%2595%259C%2520Data%2520%25EB%25B6%2584%25EC%2584%259D%25EC%258B%25A4%25EC%258A%25B5_%25EA%25B0%2595%25EC%259D%2598%25EC%259E%2590%25EB%25A3%258C.pdf%22&rsct=application%2Fpdf&st=2018-05-23T02%3A50%3A00Z&se=2018-05-23T06%3A10%3A00Z&sp=r&spr=https&sig=IHfBoLYONyxG%2FmjMOJw05p9zg1r3Q%2BllLS841YErMTo%3D&filename=Python%EC%9D%84+%ED%99%9C%EC%9A%A9%ED%95%9C+Data+%EB%B6%84%EC%84%9D%EC%8B%A4%EC%8A%B5_%EA%B0%95%EC%9D%98%EC%9E%90%EB%A3%8C.pdf)

# Python 으로 데이터 분석
## jupyter 노트북 사용
### colab 에서도 jupyter 와 유사하게 구성되어 있음
- 구글 드라이브에서 바로 데이터를 읽어서 구글 드라이브에 결과 저장이 가능함
- https://colab.research.google.com/notebooks/welcome.ipynb

## Python 데이터 주요 분석 도구 소개
### Pandas
- Excel 로 하던 작업을 python 으로 할수 있게 함
- Excel 의 경우 100만행? 정도 넘어가면 사용하기 어려움
- 예) 우리나라 2만개의 연구기관을 2명이 과학기술 통계 정보를 다 관리하고 있다고 함, 연구원이 몇명이고 예산은 얼마가 되고 하는 것을 Excel 로 다 관리하고 있다고 함 근데 이것에 따라 외국에 보내기도 하고 정책을 세우는 기초데이터라고 함
- 예) 은행의 카드 데이터 정보, 연령별 지역별 카드 발급수 등등인데 80장자리 보고서가 은행별로 다 다르므로 50개정도가 되면 4000장 자리 보고서가 된다
- 위의 예의 경우 Pandas 로 만들면 만들때는 힘들지만 쉽게 만들수 있게 된다
- 즉, Excel 로 하던 노가다성 작업을 빠르게 할수 있다
* Pandas 내용은 여기를 참조 --> http://pandas.pydata.org/pandas-docs/stable/10min.html
* http://pandas.pydata.org/pandas-docs/stable/cookbook.html

### matplotlib
- Python 시각화 도구, OPEN 소스
- 예전에 full 옵션의 경우 소프트웨어가 1억정도 수준이라
- matlab 을 흉내내서 만든 프로젝트임, 대학위주로 발전됨

### seaborn
- matplotlib 사용이 좀 어려워서 matplotlib 을 좀더 쓰기 쉽게 만들어진 시각화툴임
- 기본 default 옵션이 좋다

### statsmodels
- 통계 다운 통계를 작업할 때 사용하는 라이브러리임
- 선형 모델 등

### scikit-learn
- Python 에서 데이터분석을 할 때 장정이다 하면 scikit-learn 이라고 할 수 있다
- 통계에서는 R 이 강하지만, 머신러닝에서 R 이 좀 약함
- 1~2줄로 쉽게 적용이 가능함
* http://scikit-learn.org/stable/index.html

### 자료 가져오기 (pandas)
~~~
import pandas as pd # pandas 를 pd 로 불러온다.
url = 'https://vincentarelbundock.github.io/Rdatasets/csv/HistData/Guerry.csv'
original_df = pd.read_csv(url)
# `index_col=0`은 첫 열을 index로 지정
original_df = pd.read_csv(url, index_col=0)
original_df.head()
original_df.dropna(inplace=True)
# 이 중 재산범죄, 문해율, 재산순위, 수도까지의 거리에 대한 자료만 선택해서 다른 데이터 프레임으로 저장
df = original_df[['Crime_prop', 'Literacy', 'Wealth', 'Distance']]
# 엑셀로 저장
df.to_excel('data.xlsx')
~~~
- head() 로 데이터프레임의 첫 5행을 확인할 수 있다. .head() 에 특정 숫자를 넘겨주면 해당 숫자 만
큼의 행을 출력한다.
- .tail() 은 .head() 와 반대로 자료의 끝부분을 확인해볼 수 있다.
- 86번째 행의 "Region" 열에 NaN 이 보인다. NaN 은 'Not-a-Number'의 줄임말로 값이 없다는 뜻
- 이를 .dropna() 메소드로 제거해보자. inplace=True 옵션을 넘겨주면 실행결과를 현재 변수에 다시 저장한다. 데이터의 빠진 부분을 없앨 수 있다

### OLS 회귀분석 (statsmodels)
#### 회귀분석(regression) 이란?
- 
#### OLS 회귀분석이란?
- 선형모델이 맞지도 않지만 딱히 많이 틀리지도 않다 그래서 선형모델(직선)을 제일 많이 사용하게 된다
- OLS 회귀분석 : 추세선(어떤 기준선) 기준 데이터 오차를 가장 줄이는 방법
~~~
import statsmodels.api as sm
import statsmodels.formula.api as smf
res = smf.ols(formula='Crime_prop ~ Literacy + Wealth + Distance', data=df).fit()
print(res.summary())
res = smf.ols(formula='Crime_pers ~ Donations + Infants + Suicides', data=df).fit()
print(res.summary())
~~~

#### 주변사람 평가하는 예제(내가 주변사람을 어떻게 생각하는지 분석하는 방법)
- 엑셀에 우변에 넣을 평가항목을 넣는다
  - 성실성
  - 유머감각
  - 잘웃어준다
  - 얼마나 일하고 싶은가
  - 주말에 만나서 놀고 싶은가
- 왼쪽횡으로 사람이름을 넣는다


### 시각화 (matplotlib, seaborn)
- .regplot() 은 데이터와 선형 회귀 모형을 그래프로 나타낸다.
~~~
%matplotlib inline
import seaborn as sns
import matplotlib.pyplot as plt

# 1 x 3 그래프 배열에서 첫 번째 그래프 
plt.subplot(1, 3, 1)
sns.regplot('Literacy', 'Crime_prop', df, color='red')
# 1 x 3 그래프 배열에서 두 번째 그래프 
plt.subplot(1, 3, 2)
sns.regplot('Wealth', 'Crime_prop', df, color='blue')
# 1 x 3 그래프 배열에서 세 번째 그래프 
plt.subplot(1, 3, 3)
sns.regplot('Distance', 'Crime_prop', df, color='green')

df.plot('Literacy', 'Crime_prop', kind='scatter',color='red')
df.plot('Wealth', 'Crime_prop', kind='scatter', color='blue')
~~~

### 예측 (scikit-learn)
- .fit() 을 통하여 학습자료와 정답자료를 학습시킨다.
- 모형에 .predict() 메소드 실행하여 예측할 수 있다.
~~~
from sklearn.linear_model import LinearRegression
model = LinearRegression()
x = df[['Literacy', 'Wealth', 'Distance']] # 학습 자료
y = df['Crime_prop'] # 정답 자료
model = LinearRegression()
model.predict()
from sklearn.metrics import r2_score
r2_score(y, model.predict(x))
~~~
- knn 으로 똑같이 해보자
~~~
from sklearn.neighbors import KNeighborsRegressor
knn = KNeighborsRegressor(n_neighbors=5)
knn.fit(x, y)
r2_score(y, knn.predict(x))
~~~
- Lasso 로 똑같이 해보자
~~~
from sklearn.linear_model import Lasso
ls = Lasso()
ls.fit(x, y)
r2_score(y, ls.predict(x))
~~~

## 보고서 자동 생성
- pptx 나 docx 를 만드는 방법
### 설치
~~~
pip install firstaid
~~~

### pptx 사용
- .add() 메서드의 title= 옵션을 사용해 슬라이드 제목을 입력
- content1= 옵션으로 내용을 채울 수 있다
- .add() 의 content2= 옵션까지 사용하면, content1 에 넣은 자료는 왼쪽에 배치되며 content2 에 넣은 자료는 오른쪽에 배치된다
- firstaid 는 간단한 장표 추가정도만 되고 강력한 기능이용시엔 python-pptx 를 활용해야 함
* https://python-pptx.readthedocs.io/en/latest/
~~~
from firstaid.pptx import PPTX
p = PPTX()
p.add(title='제목입니다', content1=['첫 문장입니다', '두번째 문장입니다'])

p.add(title='제목입니다', content1=['첫 문장입니다', '두번째 문장입니다'], content2=['first sentence', 'second sentence'])
p.save('실습.pptx')
~~~
- python-pptx 활용
~~~
from pptx import Presentation
prs = Presentation('실습.pptx')
title_slide_layout = prs.slide_layouts[0]
slide = prs.slides.add_slide(title_slide_layout)
title = slide.shapes.title
subtitle = slide.placeholders[1]

title.text = "Hello, World!"
subtitle.text = "python-pptx was here!"

prs.save('실습2.pptx')
~~~

### docx 사용
~~~
from firstaid.docx import DOCX
d = DOCX()
d.add(content=['워드문서','보고서'])
d.save('실습.docx')
~~~
- 표포함
~~~
d.add(df)
d.save('실습-표포함.docx')
~~~

#### 구글검색시 아래로 검색하면
- 왠만한 종류의 예제 데이터를 구할 수 있는 곳
- 검색 : uc irvine machine learning repository
- http://archive.ics.uci.edu/ml/index.php
- 오늘 실습할 데이터 : https://archive.ics.uci.edu/ml/datasets/bank+marketing

### 데이터 나누기, 은행 마케팅 데이터 실습
- 이미 elice 에 올려놔서...
- 구분자에 ';' 으로 해서 다시 읽으면 됨
- .unique() 메소드를 실행하면 리스트에서 중복값은 제거하여 필터해준다.
~~~
df = pd.read_csv('/elice/data/bank.csv')
df = pd.read_csv('/elice/data/bank.csv', ';')
df['education'].unique()
df[df['education'] == 'unknown']

for status in df['education'].unique():
    un = df[df['education'] == 'unknown']
    un.to_csv(status + '.csv')
~~~

### 데이터 합치기
- concat axis = 0 이면 아래로, axis = 1 이면 오른쪽 옆으로 붙여라
~~~
import os
os.listdir()
primary = pd.read_csv('primary.csv')
secondary = pd.read_csv('secondary.csv')
pd.concat([primary, secondary], axis=0)

import glob
glob.glob('*.csv')
dfs = []
for fn in glob.glob('*.csv'):
    df = pd.read_csv(fn)
    dfs.append(df)
~~~

### 사이즈가 큰 데이터
- 파일 용량이 너무 큰 경우, 파일을 여러 부분으로 나눠서 가져올 수 있다.
~~~
age = 0
count = 0
test_df = pd.read_csv('/elice/data/bank.csv', chunksize=1000, sep=';')
for chunk in test_df:
    age = age + chunk['age'].sum()
    count = count + len(chunk)

age
count
age /count

for chunk in test_df:
    print(chunk.head())
~~~

# 예측모형
## 데이터 블러오기
- 헌혈관련 데이터
- https://archive.ics.uci.edu/ml/datasets/Blood+Transfusion+Service+Center
~~~
url = 'https://archive.ics.uci.edu/ml/machine-learning-databases/blood-transfusion/transfusion.data'
df = pd.read_csv(url)
df.head()
~~~
- .iloc[] 을 이용하여 원하는 부분을 선택할 수 있다. .iloc[행 번호, 열 번호] 식으로 넘겨주면 된다. 열 번호를 안 넘겨주면 전체 행만 선택되어서 나온다.
~~~
df.iloc[0]
~~~
- 이번엔 모든 행의 첫 번째 열을 선택해보자.
- 간략히 보기 위해 .head()로 본다.
~~~
df.iloc[:, 0].head()
~~~
- .iloc[-1] 로 마지막 컬럼을 선택
~~~
df.iloc[:,-1]
~~~
- 0 컬럼부터 4 컬럼 까지 출력
~~~
df.iloc[:, 0:4]
df.iloc[:, :-1]
~~~
- 마지막 컬럼을 제외한 모든 컬럼을 선택
~~~
x = df.iloc[:, :-1]
~~~
- .iloc[-1] 로 마지막 컬럼을 선택하여 y 에 저장한다.
~~~
y = df.iloc[:,-1]
~~~
- train
- test_size 옵션을 안넘겨주면 기본값으로 학습 데이터 75 %, 테스트 데이터 25 %로 나눠진다.
~~~
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(x, y)
from sklearn.linear_model import LogisticRegression
lr = LogisticRegression()
lr.fit(x_train, y_train)
lr.predict(x_test)
from sklearn.metrics import accuracy_score
accuracy_score(y_test, lr.predict(x_test))
~~~
- train 10% 로만 할때 test_size = 1 을 설정
~~~
train_test_split(x, y, test_size = 1)
~~~
- LogisticRegression 은 0 이나 1인 경우, 비가온다/비가오지 않는다 확률, Yes/No 인 경우
- KNeighborsClassifier 를 사용해보자
~~~
from sklearn.neighbors import KNeighborsClassifier
knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(x_train, y_train)
accuracy_score(y_test, knn.predict(x_test))
~~~
- predict_proba 를 쓰면 확률이 나오게 된다
~~~
knn.predict_proba(x_test)
~~~
- numpy 를 이용해 0.2 보다 큰경우 헌혈한것이다 라고 보면
~~~
p = lr.predict_proba(x_test)[:, 1]
import numpy
numpy.where(p > 0.2, 1, 0)
~~~
- LogisticRegression 의 하이퍼 파라미터를 찾아주는 옵션 LogisticRegressionCV 를 쓰면됨
~~~
from sklearn.linear_model import LogisticRegressionCV
lr = LogisticRegressionCV(Cs=100)
~~~


### 1일차 최종 실습
~~~
import pandas as pd
df = pd.read_csv('/elice/data/bank.csv', sep=';')
x = df[['age', 'balance', 'previous']]
y = df[['y']]
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score
x_train, x_test, y_train, y_test = train_test_split(x, y)
lr = LogisticRegression()
lr.fit(x_train, y_train)
accuracy_score(y_test, lr.predict(x_test))
~~~

~~~
import pandas as pd
df = pd.read_csv('/elice/data/transfusion_data.csv')
x = df.iloc[:, :-1]
y = df.iloc[:, -1]
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(x, y)
from sklearn.linear_model import LogisticRegression
lr = LogisticRegression()
lr.fit(x_train, y_train)
y_pred = lr.predict(x_test)
lr.score(x_test, y_test)
~~~

## 지표
- 환자의 경우 99% 정상 환자에 관심이 있는게 아니라 1% 암환자에게 관심이 있는 것이다
- 즉, 무조건 건강하다고 판명하는 의사는 99 accuracy 가 있지만 이사람한테 치료하려 가면 죽을수 있는 거죠
~~~
예측 양(P) 실제 양(P) -> True Positive
예측 양(P) 실제 음(n) -> False Positive
예측 음(n) 실제 양(P) -> False Negative
예측 음(n) 실제 음(ㅜn) -> True Negative
~~~
- 정밀도(Precision) : 공무원 마인드는 문제가 되면 책임이 되므로, 허가를 내준것이 문제가 되지만 허가를 내주지 않는 건 별 문제가 않된다(갑질로 보일지라도), 즉 정밀도를 중요시 한다
~~~
TP / TP + FP
~~~
- 재현도(recall) : 메르스 같은 경우 recall 이 중요하다
~~~
TP / TP + FN
~~~

### 가치판단, 정확도/정밀도/재현도 중 어떤 것으로 볼것인가?
- Accuracy(정확도) 가 중요한 시나리오
- 정밀도가 중요한 시나리오
  - 신입사원 채용
  - 날씨 강수는 정밀도가 중요
- 재현도가 중요한 시나리오
  - 메르스를 검역하는 경우
  - 서비스 장애
  - 명절대비 서비스 폭주에 대한 대응
  - 날씨 폭풍 등의 재해는 재현도가 중요

~~~
from sklearn.metrics import confusion_matrix, classification_report
confusion_matrix(y_test, y_pred)
print(classification_report(y_test, y_pred))
from sklearn.metrics import precision_score, recall_score, accuracy_score
precision_score(y_test, y_pred)
recall_score(y_test, y_pred)
accuracy_score(y_test, y_pred)
~~~

# 집단간 비교
- 디에터 두 집단 간의 차이를 비교해 봐야 할 때가 있다
## 데이터 불러오기
~~~
import seaborn as sns
%matplotlib inline
tips = sns.load_dataset('tips')
grouped = tips.groupby('sex')
grouped.get_group('Male').head()
grouped['tip'].mean()
sns.barplot('sex', 'tip', data=tips)
sns.barplot('sex', 'tip', data=tips, ci=0)
sns.barplot('sex', 'tip', data=tips, ci=None)
sns.barplot('sex', 'tip', data=tips, ci=None, palette=['red', 'yellow'])
~~~
- 매번 오차를 얘기하는데 샘플이라 그렇다, 통계에서는 항상 샘플이기 때문이다
- 학교 성적도 역시 실력의 샘플이다(시험을 잘 볼때도 있고 못볼때도 있기 때문이다)
- 오차 막대 지우려면 seaborn 홈페이지에서 api 목록에서 barplot 을 찾은후 예제를 보고 접근하면 됨.
- 막대의 색깔 바꾸기

~~~
import statsmodels.api as sm
grouped = tips.groupby('sex')
male = grouped['tip'].get_group('Male')
female = grouped['tip'].get_group('Female')
sm.stats.ttest_ind(male, female)

~~~

# 변수의 영향력
- OLS 를 사용해 속도와 알코올 농도의 상관관계를 살펴보자
- 종속변수, ~ 그리고 독립변수
~~~
import seaborn as sns
data = sns.load_dataset('car_crashes')
import statsmodels.formula.api as smf
model = smf.ols('speeding ~ alcohol', data)
result = model.fit()
result.summary()
~~~
- 예를 들어 기존 사고 여부를 나타내는 'no_previous' 를 독립변수에 추가하고 싶다면
~~~
smf.ols('speeding ~ alcohol + no_previous', data).fit().summary()
~~~

- summury 의 지표 분석
  - Adj. R-squared 는 클수록 좋고
  - AIC, BIC 는 작을수록 좋은데
  - 위의 경우 no_previous 추가하니 오히려 예측력이 떨어짐, 즉 no_previous 계수는 연관성이 적어 보임
  - 이와 반대로 변수는 의미가 없을수 있지만 해당 모델에서 빼면 않되는 변수도 있다

- 그러면 실습으로 not_distracted, ins_premium, ins_losses 를 하나씩 넣어보고 비교해 보자
~~~
model = smf.ols('speeding ~ alcohol + not_distracted', data)
model.fit().summary()
model = smf.ols('speeding ~ alcohol + ins_premium', data)
model.fit().summary()
model = smf.ols('speeding ~ alcohol + ins_losses', data)
model.fit().summary()
~~~
- 지금은 어떤 변수가 중요하나? 에 촛점이 맞춰줘 있는 설명이고 예측력을 높이는 것에 촛점이 맞춰저 있다면 좀 다르게 접근하는게 맞다

- PAC Theory : 아마도 이렇게 하면 대충 맞을 거야

## 회귀선 없애기
~~~
import seaborn as sns
data = sns.load_dataset('car_crashes')
sns.regplot(x='alcohol', y='speeding', data=data)
sns.regplot('alcohol', 'speeding', data=data, fit_reg=False)
sns.regplot('alcohol', 'speeding', data=data, scatter_kws={'color' : 'red'}, line_kws={'color' : 'orange'})
~~~

- 그외의 선 속성 바꾸기 : https://matplotlib.org/2.0.2/api/lines_api.html
~~~
sns.regplot('alcohol', 'speeding', data=data,
            scatter_kws={'color' : 'red'},
            line_kws={'color' : 'orange', 'linestyle':'dashdot'})
~~~

- 점 속성 바꾸기 : https://matplotlib.org/api/_as_gen/matplotlib.pyplot.scatter.html
~~~
sns.regplot('alcohol', 'speeding', data=data,
            scatter_kws={'color' : 'red', 's':500},
            marker='*',
            line_kws={'color' : 'orange', 'linestyle':'dashdot', 'alpha' : 5})
sns.regplot('alcohol', 'speeding', data=data,
            scatter_kws={'color' : 'red', 's':500},
            marker='p',
            line_kws={'color' : 'orange', 'linestyle':'dashdot', 'alpha' : 5})
~~~

- 세개의 변수를 사용할때는 .lmplot() 을 사용한다.
- lmplot 에도 마찬가지로 데이터 프레임을 넣고 사용할열의이름을 x 와 y 에지정한다.
- 추가로 hue= 라는값에원하는 열의이름을 명시할수있다.
- hue 는, 계열을 의미한다. 여기에는, 붓꽃의 종을 나타내는 species 를 넣 어보자.
~~~
iris = sns.load_dataset('iris')
sns.regplot(x='sepal_length', y='sepal_width', data=iris)
sns.lmplot(x='sepal_length', y='sepal_width', data=iris, hue='species')
~~~

- 그외 그래프 : python graph gallery 로 검색 : https://python-graph-gallery.com/

- 데이터 추리는 방법
~~~
iris[iris['species'].str.contains('a$')]
~~~

# 시계열 데이터
- 데이터는 Peyton Manning 이라는 미식축구 선수의 매주 위키피디아 페이지 조회수를 모아놓은 것 이다.
~~~
import pandas as pd
%matplotlib inline
url = 'https://raw.githubusercontent.com/facebook/prophet/master/examples/example_wp_peyton_manning.csv'
df = pd.read_csv(url)
data = df[:100]
data.plot()
~~~
- faceboot 의 Prophet 을 쓰려면 무조건 컬럼명이 ds, y 여야 한다
- 그래서 아래처럼 컬럼명을 바꿀수 있다
~~~
df.columns = ['date', 'view']
~~~
- 날짜 형태로 변경
~~~
df['ds'] = pd.to_datetime(df['ds'])
~~~
- 연도, 월만 알아본다
~~~
df['ds'].dt.year.head()
df['ds'].dt.month.head()
~~~
- 연도만 그룹핑
~~~
years = df.groupby(df['ds'].dt.year)
~~~
- 연도로 그룹핑한 데이터만 그래프를 그려봄
~~~
group2008 = years.get_group(2008).set_index('ds')
group2015 = years.get_group(2015).set_index('ds')
group2008.plot()
group2015.plot()
~~~

## 이동평균(구간의 평균)
- 비트코인, 주식등의 시계열 데이터 등의 구간 평균
- 데이터에 .rolling() 을 해보자. window=30 으로 하여 최근 30일 간의 이동평균을 구한다.
- window 를 늘려서 그래프를 좀더 부드럽게 바꿀수 있다
~~~
df['y'].rolling(window=30).mean().plot()
df['y'].rolling(window=90).mean().plot()
~~~
- 여려개를 동시에 그려보자
~~~
df['y30'] = df['y'].rolling(window=30).mean()
df['y90'] = df['y'].rolling(window=90).mean()
df.plot()
~~~

## Prophet
### Prophet 설치
- https://facebook.github.io/prophet/
~~~
pip install fbprophet
~~~
### 초기화
~~~
from fbprophet import Prophet
import numpy as np
import pandas as pd

url = "https://raw.githubusercontent.com/facebook/prophet/master/examples/example_wp_peyton_manning.csv"
df = pd.read_csv(url)
df['y'] = np.log(df['y'])
df.tail()
sns.distplot(np.log(df['y']))

m = Prophet()
m.fit(df)
~~~
- 미래의 dataframe 을 미리 만들어보자.
- .make_future_dataframe() 함수에 periods 라는 옵션으로 데이터프레임을 만들어 놓을 수 있다.
- periods=365 로 지정해놓으면 1년, 365일만큼의 데이터프레임 이 더 생성된다.
~~~
future = m.make_future_dataframe(periods=365)
future.head()
~~~
- Prophet 모델 뒤에 .predict() 를 하여 예측 모형을 만들어보자.
- .predict() 에 기존에 생성한 future 변수를 넘겨준다
- 그래프에서 검은 점은 실제 값을 의미하고, 파란선 은 m.predict(future) 로 구한 예측값을 의미한다. 파란 음영으로 된 부분은 신뢰구간을 의미한다.
~~~
forecast = m.predict(future)
future.shape
forecast.tail()
m.plot(forecast)
~~~
- .plot_components() 를 확인하면 기본 값으로 추세, 연간 패턴, 주간 패턴을 보여준다.
~~~
m.plot_components(forecast);
~~~
## Seasonality
~~~
m2 = Prophet()
m2.add_seasonality(name='monthly', period=30.5, fourier_order=5)
m2.fit(df)
forecast = m2.predict(future)
m2.plot_components(forecast);
~~~
- 시계열 데이터는 랜덤하게 train, test 데이터를 나누지 않고, 특정 구간을 잘라서 train, test 데이터를 나눈다 : 당연히 그래야 겠지
  - 랜덤하게 데이터를 학습해 봐야 의미가 없다

## Holidays and Special Events
- 비주기적으로 반복되지만 반복은 되는 그런날 "슈퍼볼" 때는 급격하게 많은 조회수를 기록하게 된다, 꼭 휴일이 아니더라도
~~~
datetimes = pd.to_datetime([
'2008-01-13', '2009-01-03', '2010-01-16', '2010-01-24', '2010-02-07', '2011-01-08', '2013-01-12', '2014-01-12', '2014-01-19', '2014-02-02', '2015-01-11', '2016-01-17', '2016-01-24', '2016-02-07'
])


playoffs = pd.DataFrame({'holiday': 'playoff', 'ds': datetimes,
    'lower_window': 0,
    'upper_window': 1,})

playoffs

superbowls = pd.DataFrame({
'holiday': 'superbowl',
'ds': pd.to_datetime(['2010-02-07', '2014-02-02', '2016-02-07']), 'lower_window': 0,
'upper_window': 1,})
holidays = pd.concat((playoffs, superbowls))

holidays

m = Prophet(holidays=holidays)
forecast = m.fit(df).predict(future)

m.plot_components(forecast);
~~~

## 교차검증
- GridSearchCV 를 사용함
- 3, 9, 27 을 3번 해봐라, 이걸 5 번 실행해라
~~~
from sklearn.model_selection import GridSearchCV
knn = GridSearchCV(KNeighborsClassifier(), {'n_neighbors': [3, 9, 27]}, cv=5)
knn.best_params_
~~~


## 2일차 종합실습
~~~
import pandas as pd
df = pd.read_csv('/elice/data/bank.csv', sep=";")
groupedHousing = df.groupby('housing')
housing_yes = groupedHousing['balance'].get_group('yes')
housing_no = groupedHousing['balance'].get_group('no')
housing_yes.mean()
housing_no.mean()
import statsmodels.api as sm
sm.stats.ttest_ind(housing_yes, housing_no)
import seaborn as sns
sns.barplot('housing', 'balance', hue='marital', data=df, estimator=sum)
import statsmodels.formula.api as smf
smf.ols('duration ~ campaign + previous', df).fit().summary()
~~~
