# Use Cases #
UC1 Load  
UC2 Save  
UC3 Edit  
UC4 Compare  
UC5 Copy

# Description #
## UCX Example ##  
*Use Case-based Req. 문서 7페이지를 참고하세유*
### X.1 Preconditions: ###
전제조건 : 이 UC가 발생하기 전에 다른 유스케이스는 어떤 상태여야만 하는가?
### X.2 Main Flow: ###
주된 흐름
### X.3 Subflows: ###
독자가 더 잘 이해할 수 있도록, Main을 좀 더 상세하게 설명한 것  
### X.4 Alternative Flows: ###
예외상황 ; 어떤 오류가 발생할 수 있는가? 

## UC1 Load ##
### 1.1 Preconditions: ###
1. 최소 두 개 이상의 파일이 준비되어 있어야 한다.  
사용자는 프로그램을 켜고 로드 버튼을 눌러 파일을 불러온다. 파일은 스트링 형태로 편집창에 보여지며, 2개의 편집창에 대해 각각 로드를 할 수 있다. 
### 1.3 Subflows: ###
 [S1] 로드 버튼이 클릭되면, 탐색창이 열린다. 사용자는 탐색창에서 폴더 트리를 탐색하여 원하는 파일이 있는 곳에 도달한다. 거기서 파일을 클릭한 뒤, 확인 버튼을 누르면 파일이 편집창에 나타나게 된다.
 
### 1.4 Alternative Flows: ###
[E1] 선택된 파일이 0개 혹은 1개뿐이면 실행이 되지 않거나 에러 메시지를 띄운다.  

## UC2 Save ##
### 2.1 Preconditions: ###
1. Save를 실행하기 위해서 Load가 완료되어 있어야 한다.  

### 2.2 Main Flow: ###
Load를 한 뒤에 사용자는 언제든지 Save 버튼을 클릭하여 편집창의 내용을 저장할 수 있다. 이 때 새로운 파일에 저장되는 것이 아니라 Load할 때 선택한 파일에 저장이 된다. 따라서 Load한 파일은 편집창의 내용으로 덮어써지게 된다. 이 때 편집창의 내용은 스트링 형태로 저장된다.
 ### 2.3 Subflows: ###
없음.

### 2.4 Alternative Flows: ###
[E1] Load가 실행된 후가 아니면 Save는 실행되지 않는다.  

## UC3 Edit ##
### 3.1 Preconditions: ###
1. Edit를 실행하기 위해서 Load가 완료되어 있어야 한다.  

### 3.2 Main Flow: ###
사용자는 불러온 파일에 대해 언제든지 Edit 버튼을 눌러 수정할 수 있다. 사용자는 편집창에서 새로운 문자열을 추가하거나 삭제할 수 있으며, 공백도 얼마든지 추가/삭제할 수 있다.
### 3.3 Subflows: ###

### 3.4 Alternative Flows: ###
[E1] Load가 실행된 후가 아니면 Save는 실행되지 않는다.  

## UC4 Compare ##
### 4.1 Preconditions: ###
1. Compare를 실행하기 위해서 Load가 완료되어 있어야 한다.  

### 4.2 Main Flow: ###

### 4.3 Subflows: ###

### 4.4 Alternative Flows: ###
[E1] Load가 실행된 후가 아니면 Compare는 실행되지 않는다.  

## UC5 Copy ##
### 5.1 Preconditions: ###
1. Copy를 실행하기 위해서 Load 실행 후 Compare가 완료되어 있어야 한다.  

### 5.2 Main Flow: ###

### 5.3 Subflows: ###

### 5.4 Alternative Flows: ###  
[E1] Load와 Compare가 실행된 후가 아니면 Copy는 실행되지 않는다.  
