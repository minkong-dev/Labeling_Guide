# 데이터 레이블링 가이드

|Version|Comment|Writer|
|:-------:|:-------:|:------:|
|1.0.0|가이드 초안|Author|
|1.0.1|가이드 초안 수정|Author|



## **데이터 개요**

> YOLO 모델을 통한 객체의 탐지를 목적으로 하며, 이를 수행하기 위해 Bounding Box Labeling을 진행

## 클래스

```
0:"Standing",
1:"Lying",
2:"Farrowing",
3:"Nothing",
4:"Farrow_start",
5:"Farrow_end",
6:"Hand"
```

## 라벨링 툴

- labelImg (Yolo annotation)  

<left>  
<p align="left"><img src="Readme_asset/image_origin.png" width="600" height="500"></p>

**<원본이미지>**  

</left>  


<left>  

![저장될 YOLO 라벨 형식(txt file)](Readme_asset/saved_label.png)  
**<저장될 YOLO 라벨 형식>**  

</left>  


<left>  

![라벨 클래스, 클래스 텍스트파일](Readme_asset/classes_file.png)  
**<라벨 클래스 정의 파일>**  

</left>  


<left>  

<p align="left"><img src="Readme_asset/on_bbox.png" width="1000" height="500"></p>

**<라벨링 툴 메인 화면>**  

</left>  



** **모든 라벨링은 Bounding Box를 그릴 대상의 상하좌우 끝부분 라인에 맞춰 진행**


## Standing

### **Case**

- 모돈의 **등이 천장을 향하면서** **몸이 바닥과 떨어져 있는 경우**
- 모돈의 **다리가 수직방향으로 직립해 있는 경우**

### **Draw**

- 모돈의 머리가 보이는 경우, 머리부터 꼬리까지 라벨링
- 모돈의 머리가 보이지 않는 경우 보이는 부분부터 꼬리까지 라벨링

### **Example**
<p align="left"><img src="Readme_asset/standing.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/standing2.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/standing3.png" width="600" height="500"></p>


## **Lying**

### **Case**

- 돼지의 **몸 측면이 보이고**, **다리가 몸의 수직으로 뻗은 경우**
- **다리가 수직 바 밖으로 나와있는 경우**
- 돼지의 **등이 천장을 향하면서 바닥에 몸이 붙어있는 경우 (주저앉음)**

### **Draw**

- Standing 클래스의 Draw 파트와 동일
- 스톨 밖으로 다리가 나와있는 경우, 다리 끝을 포함해 라벨링

### **Example**
<p align="left"><img src="Readme_asset/Lying1.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/Lying2.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/Lying3.png" width="600" height="500"></p>


## **Nothing**

### **Case**

- 분만중인 자돈이 자궁에서 **완전히 탈출한 이후**인 경우
- 스톨 안쪽에서 먼저 **분만되어 자궁 근처를 돌아다니는** 자돈
- **분만 관련 클래스에 해당하지 않는** 자돈

### **Draw**

- 분만이 완료되어 자궁에서 완전히 분리된 자돈에 대해 라벨링
- 모돈 주위를 배회하는 먼저 나온 자돈에 대해 라벨링

### **Example**
<p align="left"><img src="Readme_asset/nothing.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/nothing2.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/nothing3.png" width="600" height="500"></p> 


## Farrow_start

### **Case**

- 자궁에서 **자돈의 몸체 일부가 돌출된 경우**
- 돌출된 **자돈의 해당 몸체 부위가 완전히 나오기 전까지의 경우까지**
    - Ex)  코가 돌출된 이미지부터 목 부위까지 돌출된 경우까지 
           발이 돌출된 이미지부터 허벅지까지 돌출된 경우까지

### **Draw**

- 돌출된 몸체 일부의 끝부터 자궁까지 라벨링
- 자궁의 폐색(수직, 수평바에 가려진) 케이스에 대한 라벨링
    - 자궁 완전 폐색
        
        ⇒ 라벨링 하지 않음
        
    - 자궁 부분 폐색
        - 분만중인 자돈이 완전 폐색되는 경우
            
            ⇒  라벨링 하지 않음

        - 분만중인 자돈이 부분 폐색된 경우
            
            ⇒  수직/수평바를 넘어 또는 사이로 보이는 경우 폐색 부위를 고려하여 폐색 영역을 포함해 라벨링
            
        - 분만중인 자돈이 폐색되지 않은 경우
            
            ⇒ 해당 객체부터 자궁까지 라벨링

            
    - 자궁 폐색되지 않음
        - 분만중인 자돈이 완전 폐색되는 경우
            
            ⇒ 라벨링 하지 않음

        - 분만중인 자돈이 부분 폐색된 경우
            
            ⇒  수직/수평바를 넘어 또는 사이로 보이는 경우 폐색 부위를 고려하여 폐색 영역을 포함해 라벨링
            
        - 분만중인 자돈이 폐색되지 않는 경우
            
            ⇒ 해당 객체부터 자궁까지 라벨링
            


### **Example**
<p align="left"><img src="Readme_asset/farrow_start.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/farrow_start2.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/start부분폐색(자궁및자돈)2.png" width="600" height="500"></p> 
<p align="left"><img src="Readme_asset/farrow_start_occlusion.png" width="600" height="500"></p> 


## **Farrowing**

### **Case**

- 돌출된 **자돈의 해당 몸체 부위가 완전히 나온 이후**
    - Ex) 얼굴부터 목 부위까지 돌출된 이후  
    - Ex) 발부터 허벅지까지 돌출된 이후  
- **분만 과정상 마지막으로 나와야할 부위가 절반 가량까지 나온 경우까지**  
    - Ex) 하체부터 분만이 시작되었을 경우, 머리의 절반(귀 근처)까지 나온 경우까지  
    - Ex) 머리부터 분만이 시작되었을 경우, 다리의 절반(무릎)까지 나온 경우까지  

### **Draw**

- 자궁의 폐색(수직, 수평바에 가려진) 케이스에 대한 라벨링
    - 자궁 완전 폐색
        - 분만중인 자돈이 완전 폐색되는 경우
            
            ⇒ 라벨링 하지 않음
            
        - 분만중인 자돈이 폐색되지 않는 경우
            
            ⇒  라벨링 하지 않음 
              - 먼저 분만되어 배회중인 자돈이 스톨에 가려졌다 나타나는 경우에 분만자돈과 혼동될 우려가 있음
              
            
    - 자궁 부분 폐색
        - 분만중인 자돈이 완전 폐색되는 경우
            
            ⇒  라벨링 하지 않음
            
        - 분만중인 자돈이 부분 폐색된 경우
            
            ⇒  수직/수평바를 넘어 또는 사이로 보이는 경우 폐색 부위를 고려하여 폐색 영역을 포함해 라벨링

        - 분만중인 자돈이 폐색되지 않는 경우
            
            ⇒ 해당 객체부터 자궁까지 라벨링
            

    - 자궁 폐색되지 않음
        - 분만중인 자돈이 완전 폐색되는 경우
            
            ⇒ 라벨링 하지 않음

        - 분만중인 자돈이 부분 폐색된 경우
            
            ⇒  수직/수평바를 넘어 또는 사이로 보이는 경우 폐색 부위를 고려하여 폐색 영역을 포함해 라벨링

        - 분만중인 자돈이 폐색되지 않는 경우
            
            ⇒ 해당 객체부터 자궁까지 라벨링
            


### **Example**
<p align="left"><img src="Readme_asset/farrowing.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/farrowing2.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/farrowing부분폐색(자궁및자돈)2.png" width="600" height="500"></p> 
<p align="left"><img src="Readme_asset/farrowing_occlusion.png" width="600" height="500"></p>


## **Farrow_end**

### **Case**

- **분만 과정상 마지막으로 나와야할 부위가 절반 이상 나온 경우**
    - Ex) 하체부터 분만이 시작되었을 경우, 머리가 절반(귀 근처) 이상 나온 경우  
    - Ex) 머리부터 분만이 시작되었을 경우, 다리가 절반(무릎) 이상 나온 경우  
- **자궁에서 떨어진 이후**엔 **해당 클래스를 부여하지 않음**

### **Draw**

- 자궁에서부터 먼저 분만된 부위 끝까지 라벨링
- 수직/수평바를 넘어 또는 사이로 보이는 경우 폐색 부위를 고려하여 폐색 영역을 포함해 라벨링


### **Example**
<p align="left"><img src="Readme_asset/farrow_end.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/farrow_end2.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/end부분폐색(자궁및자돈)2.png" width="600" height="500"></p> 


## **Hand**

### **Case**

- **인공분만을 목적으로 손이 돼지의 몸체에 맞닿아있는 경우**

### **Draw**

- 인공분만을 하고있는 자궁부터 사람의 팔꿈치까지 라벨링
  - 사람의 팔을 머리나 어깨가 가려 손이나 팔의 일부만 보이는 경우, 보이는 부분에 대해서만 라벨링
- 인공분만 과정에서 자돈이 보이는 경우 손과 함께 자돈에게 분만 클래스 라벨링

### **Example**
<p align="left"><img src="Readme_asset/Hand(arm).png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/Hand.png" width="600" height="500"></p>
<p align="left"><img src="Readme_asset/Hand_Farrow_end.png" width="600" height="500"></p> 


## **의논**

- 수직/수평바를 넘거나 사이로 보이지 않는 폐색되는 경우 폐색 부분을 포함하고 라벨링  (민규)  
- 수직/수평바를 넘거나 사이로 보이지 않는 폐색되는 경우 폐색 부분을 제외하고 라벨링  (우진)  
