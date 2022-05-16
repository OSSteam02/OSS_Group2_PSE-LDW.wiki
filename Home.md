# 기숙사 체온 기록 시스템

### 수기로 관리하기 번거로운 체온관리, OSS_02의 프로그램으로 작성해보세요



## 체온 기록 시스템

매일 기록해야하는 체온. 
하지만 누가 열이 있는지, 누가 기록했는지 수기를 일일이 확인할 수는 없기에 프로젝트를 기획해 보았습니다.

## 지원하는 기능

누가, 언제, 측정 온도, 얼마나 측정했는지를 보여드립니다. 

## 함수

### 1. CREATE
    날짜, 학번, 이름, 방호수, 체온을 입력합니다.
<img width="141" alt="image" src="https://user-images.githubusercontent.com/100828618/168543630-f4341c3d-fc39-4e60-bbdc-c44f91a81eaa.png">

### 2. READ
    CREATE에서 입력한 정보를 인덱스 별로 읽습니다.
<img width="419" alt="image" src="https://user-images.githubusercontent.com/100828618/168543770-8fd96d97-bc08-4470-9cee-b3fe8adb560f.png">

### 3. UPDATE
    입력했던 정보 중 Index를 입력하여 해당 index의 정보를 수정합니다.
<img width="451" alt="image" src="https://user-images.githubusercontent.com/100828618/168543933-70bad222-7cad-4fdb-95e6-43d9336196d4.png">

### 4. DELETE
    학번과 날짜를 입력하면 해당 날짜와 학번을 가진 데이터를 삭제합니다
<img width="423" alt="image" src="https://user-images.githubusercontent.com/100828618/168544413-4549f5e9-e7a9-46ed-bc8c-e840f57a6aed.png">

### 5. Save
    조회기능에 출력되는 자료들을 temperature.txt 파일로 저장한다
<img width="552" alt="image" src="https://user-images.githubusercontent.com/100828618/168544821-2bef8270-348a-4066-bd8e-bf76bd10c9af.png">

### 6. Upload
    해당 디렉토리에 temperature.txt 파일이 존재하는지 확인하고 가져온다.
<img width="502" alt="image" src="https://user-images.githubusercontent.com/100828618/168545012-cd2ca932-d4e2-4571-acc9-0d0e59c6535b.png">

### 7. Search_Name
    이름을 검색하여 해당 이름으로 기록된 정보를 모두 출력한다.
<img width="431" alt="image" src="https://user-images.githubusercontent.com/100828618/168588799-415ce53e-899f-43a9-82f4-0813c9c018a0.png">

### 8. Search_Date
   날짜를 검색하여 해당 날짜로 기록된 정보를 모두 출력한다.
<img width="431" alt="image" src="https://user-images.githubusercontent.com/100828618/168589044-0da97349-c5c7-45b5-9ee5-4c867b675a26.png">

### 9. Search_temp
   특정 온도를 입력하여 그 체온보다 높은 기록들을 모두 출력한다.
<img width="461" alt="image" src="https://user-images.githubusercontent.com/100828618/168589168-7cf88897-a25b-4e1d-994d-a41cd4b4c45a.png">

### 10. Search_Penalty
   사람 이름을 검색하면 지난 3일간 그 사람의 벌점 누적 점수를 확인할 수 있다.

