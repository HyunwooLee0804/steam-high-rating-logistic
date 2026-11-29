# 스팀 게임 고평점 여부 예측 (로지스틱 회귀 이진 분류)

- 작성자: 이현우 (학번: 2025000616, 인덕대학교 컴퓨터소프트웨어학과)
- 데이터셋: Kaggle `Top 1000 Steam Games (2024–2026)` (`steam_games_2026.csv`, 1,000행 · 12열)
- 타깃: `Review_Score_Pct` 중앙값 이상 여부(`target` 0/1)
- 전처리: `Release_Date` → `출시연도`, `All_Tags` → `태그수`, `Primary_Genre` · `Steam_Deck_Status` 범주형 처리, `SimpleImputer` · `StandardScaler` · `OneHotEncoder` (데이터 누수 변수 제외)
- 평가 결과(테스트 200개): 혼동행렬 `TN 56 · FP 40 · FN 30 · TP 74`, 정확도 `0.65`, 정밀도 `0.65`, 재현율 `0.71`, F1 `0.68`
