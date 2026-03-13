# 데이터 레이블링 가이드 (Queued)

|Version|Comment|Writer|Date|
|:-------:|:-------:|:-------:|:-------:|
|1.0.0|non-relese 가이드 초안 작성|김민규, 송우진|2025.09.26|
|1.1.0|Womb 외 클래스 3개 추가|김민규, 송우진|2025.09.29|
|1.1.1|수평바 형태별 가이드 추가(라벨링 이후 작업)|김민규, 송우진|2025.10.14|

## **데이터 개요**

> YOLO 모델을 통한 객체의 탐지를 목적으로 하며, 이를 수행하기 위해 Bounding Box Labeling을 진행

## 클래스

```
0:"Standing",
1:"Lying",
2:"Farrowing",
3:"Nothing",
4:"Womb",
5:"Farrow_start",
6:"Farrow_end",
7:"Hand",
8:"Farrowed",
9:"Piglet",
10:"Flat_H_bar"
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



💭 **모든 라벨링은 Bounding Box를 그릴 대상의 상하좌우 끝부분 라인에 맞춰 진행**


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

완벽하게 모돈에서 분리된 객체에 한해, 

- **자돈이 아닌 태반 및 태아막**이 배출된 경우
- **태반이나 태아막에 과도하게 싸여**, 태반 및 태아막과 구분하기 어려운 자돈 
- **정상적인 건강상태를 벗어난 자돈**인 경우 ( 흑자, 체미, 미라 등 )

### **Draw**

- 박스 안에 형태 전부가 포함되도록 라벨링
- 폐색되었을 경우, 폐색 부위를 제외하고 라벨링

### **Example**

사진 추가 예정


## **Womb**

### **Case**

- 누워있는 모돈의 음부가 **명확하게 식별**되는 경우
- 주저앉거나 일어서 있는 모돈의 음부가  **명확하게 식별**되는 경우 
- 누워있는 모돈의 음부가 **수직 및 수평바를 넘어** 식별 가능할 경우 

### **Draw**

- **색, 돌출, 체형 라인**을 기준으로 모돈의 엉덩이 부위에서 구분지어지는 지점부터 음부 끝까지 라벨링 
- 폐색되었을 경우, **음부 뿌리에서부터 3/4 이상 보일 경우에만** 폐색 부위를 제외하고 라벨링
- **음부 뿌리를 제외한 부분이 폐색되었을 경우**에는 라벨링 하지 않음 ( 엉덩이쪽 음부 뿌리를 제외한 부분이 가려진 경우 )

### **Example**

사진 추가 예정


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



## **Farrowed**

### **Case**

- 분만 중이던 자돈이 **모돈의 음부와 완전히 분리되어** 바닥에 맞닿아 누워있는 경우
- 비교적 최근 분만되어 **양수, 혈흔 등의 분만흔적**이 뚜렷한 경우

### **Draw**

- 박스 안에 형태 전부가 포함되도록 라벨링
- 폐색되었을 경우, 폐색 부위를 제외하고 라벨링

### **Example**

사진 추가 예정


## **Piglet**

### **Case**

- **양수, 태아막, 태반, 탯줄**이 제거된 자돈

### **Draw**

- 박스 안에 형태 전부가 포함되도록 라벨링
- 폐색되었을 경우, 폐색 부위를 고려하여 라벨링 

### **Example**

사진 추가 예정




## **H_bar**

### **Case**

- 스톨 하단부 수평바에 대한 라벨링
- 옆에 존재하는 기둥의 용접부위를 기준으로 설정
- 용접부위가 보이지 않을 시 해당 기둥 상단 원형 또는 하단 네모 모양의 판을 기준으로 설정

#### **HD_bar**

- 모돈이 수평바 일부를 가려 기준을 잡지 못하는 경우  
-> 모돈의 해당 부위를 포함하여 라벨링(새로운 기준점으로 계산)  
- 모돈이 수평바 기준점(오른쪽/왼쪽 기둥, 중앙 수평바)중 2가지 이상 가린 경우 라벨링을 하지 않음

#### **Example**
<p align="left"><img src="bar_type/H.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/H2.png" width="600" height="500"></p>  


#### **F_bar**

- 수평바의 두께가 일정하며 직선 형태로 이어진 경우  
-> 해당 유형의 바는 용접부위를 기준으로 잡을 수 없어 두께에 맞게 라벨링

#### **Example**
<p align="left"><img src="bar_type/F2.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/F.png" width="600" height="500"></p>  



#### **D_bar**

- 수평바의 두께가 일정하지만 양쪽이 연결이 되지 않은 경우  
-> 해당 유형의 바는 용접부위를 기준으로 잡을 수 없어, 기둥 하단에 배치된 네모 모양의 판을 기준으로 잡고 라벨링. 만약, 네모 모양의 판이 없을 경우 수평바의 두께로 라벨링

#### **Example**
<p align="left"><img src="bar_type/D.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/D2.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/D3.png" width="600" height="500"></p>  



#### **M_V_bar**
- 수평바의 중앙과 양쪽 끝의 두께가 다른 경우의 형태를 M으로 지칭
- 형태가 M 이면서 수평바 중앙이 V자 형태를 보이는 경우  

#### **Example**
<p align="left"><img src="bar_type/MV.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/MV2.png" width="600" height="500"></p>  



#### **M_V_bar_diff**
- M의 형태를 가지지만 정상적인 V자 형태를 그리지 못하는 경우
- 수평바가 아래로 내려와있는 경우

#### **Example**
<p align="left"><img src="bar_type/MVD.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/MVD2.png" width="600" height="500"></p>



#### **M_F_bar**
- M의 형태를 가지고 수평바 중간이 평평한 형태를 보이며 안/밖으로 나가있지 않은 경우
- 

#### **Example**
<p align="left"><img src="bar_type/MF.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/MF2.png" width="600" height="500"></p>



#### **M_F_bar_inside**
- M의 형태를 가지고 수평바 중간이 평평한 형태를 보이며 스톨 안쪽으로 들어와있는 경우

#### **Example**
<p align="left"><img src="bar_type/MFI.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/MFI2.png" width="600" height="500"></p>



#### **M_F_bar_outside**
- M의 형태를 가지고 수평바 중간이 평평한 형태를 보이며 스톨 바깥쪽으로 나가있는 경우

#### **Example**
<p align="left"><img src="bar_type/MFO.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/MFO2.png" width="600" height="500"></p>



#### **U_bar**
- 수평바의 형태가 U자 형태를 보이는 경우

#### **Example**
<p align="left"><img src="bar_type/U.png" width="600" height="500"></p>
<p align="left"><img src="bar_type/U2.png" width="600" height="500"></p>





---
  
-> 지금 이 상태의 수평바 결과로 자궁이 폐색되어 분만되어 나오는 자돈을 판단하기엔 여전히 어려움이 있을 듯  
-> 추후 가려진 수평바와 가려지지 않은 수평바의 계산한다면 괜찮을수도?  (HD_bar에 해당하는 bar를 가려진 수평바로)  
-> 가려진 수평바의 기준을 수평바 1층이라도 가리고 있으면 가려진 수평바로?
