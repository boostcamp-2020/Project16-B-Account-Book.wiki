<img src="https://user-images.githubusercontent.com/38288479/99702565-493df880-2ad9-11eb-841d-6f9d56b40be4.png" width="300" height="200" />

## 🚀 Week 2 산출물 정리 


<details>
  <summary>🔖 <b>BackLog</b></summary>

- [Account-book-B조 BackLog](https://docs.google.com/spreadsheets/d/1jDDLhGgcqhkpBpCpS5ui8E4Z4kdRiSQWJPjWyCyrodg/edit#gid=0)
</details>

<details>
  <summary>🔖 <b>기술 관련 공유</b></summary>
  
- [Redux-toolkit](https://github.com/boostcamp-2020/Project16-B-Account-Book/wiki/Redux-toolkit)
- [Webpack-config](https://github.com/boostcamp-2020/Project16-B-Account-Book/wiki/Webpack)
- [Rechart](https://github.com/boostcamp-2020/Project16-B-Account-Book/wiki/Rechart)
- [d3-scale, d3-scale-chromatic](https://github.com/boostcamp-2020/Project16-B-Account-Book/wiki/d3-scale,-d3-scale-chromatic)

</details>

<details>
  <summary>🔖 <b>Github Action Script 적용</b></summary>
  
- [Github Action Script 적용](https://github.com/boostcamp-2020/Project16-B-Account-Book/wiki/Github_Action)



</details>

<details>
<summary>🔖 <b>FE 구조설정 </b> <b></b></summary>
    📦src<br/>
     ┣ 📂components<br/>
     ┃ ┣ 📂containers<br/>
     ┃ ┃ ┣ 📜DashboardContainer.jsx<br/>
     ┃ ┃ ┗ 📜LoginFormContainer.jsx<br/>
     ┃ ┗ 📂presentational<br/>
     ┃ ┃ ┣ 📂common<br/>
     ┃ ┃ ┃ ┣ 📜Header.jsx<br/>
     ┃ ┃ ┃ ┣ 📜Layout.jsx<br/>
     ┃ ┃ ┃ ┣ 📜Sidebar.jsx<br/>
     ┃ ┃ ┣ 📜DashboardPieChart.jsx<br/>
     ┃ ┃ ┣ 📜DashboardVisualExpense.jsx<br/>
     ┃ ┃ ┗ 📜LoginForm.jsx<br/>
     ┣ 📂pages<br/>
     ┃ ┣ 📜AccountBookPage.jsx<br/>
     ┃ ┣ 📜AnalysisPage.jsx<br/>
     ┃ ┣ 📜CalendarPage.jsx<br/>
     ┣ 📂services<br/>
     ┃ ┗ 📜api.js<br/>
     ┗ 📜App.jsx<br/>
- presentational / container component 로 분리<br/>

&nbsp; &nbsp; &nbsp; - presentational: 상태관리가 이루어지 않는 컴포넌트<br/>
&nbsp; &nbsp; &nbsp; - container: 리덕스와 연동되어 있는 컴포넌트<br/>
- slice.js -> ducks 패턴을 적용<br/>

</details>

<details>
<summary>🔖 <b>DashBoard 디자인</b> </summary>

- `대시보드 화면 (Main 화면)`
    - Header & sidebar 구현
![image](https://user-images.githubusercontent.com/13073517/100433166-059d4d00-30de-11eb-8277-c5056e89d9a9.png)

- `반응형 웹 구현`
    - @media query 적용
    - 특정 사이즈 이하면 햄버거 버튼 생성 + sidebar 사라짐
![image](https://user-images.githubusercontent.com/13073517/100433716-cde2d500-30de-11eb-9c41-62afdea6e8df.png)


- `recharts 라이브러리를 활용한 통계 차트 구현`
    ![](https://i.imgur.com/FBVNhHS.png)

</details>

