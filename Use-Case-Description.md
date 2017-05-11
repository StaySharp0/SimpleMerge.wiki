# Use Cases #
UC1 Load  
UC2 Save  
UC3 Edit  
UC4 Compare  
UC5 Copy

# Description #
*논의사항 : compare하고 edit을 하면 실시간으로 compare 결과를 보여주나?*
## UC1 Load ##
### 1.1 Preconditions: ###
1. 최소 두 개 이상의 파일이 준비되어 있어야 한다.  

### 1.2 Main Flow: ###
SimpleMerge 프로그램에는 동일한 편집창 두 개가 나란히 붙어 있다. 각 편집창마다 Load와, Save, Edit 버튼이 있으며, 사용자는 Load 버튼을 눌러 원하는 파일을 편집창에 불러올 수 있다. 파일은 스트링 형태로 편집창에 보여진다.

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
없음.

### 3.4 Alternative Flows: ###
[E1] Load가 실행된 후가 아니면 Save는 실행되지 않는다.  

## UC4 Compare ##
### 4.1 Preconditions: ###
1. Compare를 실행하기 위해서 Load가 완료되어 있어야 한다.  

### 4.2 Main Flow: ###
SimpleMerge 프로그램은 양쪽 편집창의 파일을 비교하여 서로 다른 부분을 알려주는 Compare 기능을 제공한다. Compare 버튼은 메인 창에 존재한다. 사용자가 Compare 버튼을 누르면, 각각의 편집창에서 서로 다른 부분을 배경색을 넣어 라인 단위로 보여준다. 왼쪽의 편집창에서는 오른쪽 편집창과 비교하여 차이가 있는 라인의 배경색을 변경하며, 오른쪽 편집창에서는 왼쪽의 편집창과 비교하여 차이가 있는 라인의 배경색을 변경하여 보여준다. 라인 단위로 배경색을 바꾸어 보여주기 때문에 차이가 있는 모든 부분들은 블록 단위로 표현된다. 블록 옆에는 블록을 가리키는 커서가 있으며, 그 커서를 위 아래로 이동하면서 각각의 블록을 가리킬 수 있다.
### 4.3 Subflows: ###
없음.
### 4.4 Alternative Flows: ###
[E1] Load가 실행된 후가 아니면 Compare는 실행되지 않는다.  

## UC5 Copy ##
### 5.1 Preconditions: ###
1. Copy를 실행하기 위해서 Load 실행 후 Compare가 완료되어 있어야 한다.  

### 5.2 Main Flow: ###
사용자는 Copy 기능을 통하여 양 편집창의 내용을 Merge할 수 있다. Copy기능을 구현하는 버튼으로는 Copy to Right와 Copy to Left가 있는데, 둘 다 Compare와 함께 메인창에 존재한다. 사용자가 Copy to Right 버튼을 클릭하면 왼쪽 편집창에서 Compare를 통해 구별된 라인 블록들 중 커서가 가리키고 있는 블록이 오른쪽 편집창을 덮어쓰게 된다. 이 때 모든 영역을 덮어쓰는 것은 아니며, 차이가 발생하는 부분만 덮어쓰게 된다. 사용자는 커서를 움직여서 다른 블록들도 마찬가지로 오른쪽 편집창을 덮어쓰게 할 수 있다. 그래서 Copy to Right를 하는 블록이 많아질수록 오른쪽 편집창의 내용은 왼쪽과 비슷해지게 된다. Copy to Left의 경우도 마찬가지이다.
### 5.3 Subflows: ###
없음.
### 5.4 Alternative Flows: ###  
[E1] Load와 Compare가 실행된 후가 아니면 Copy는 실행되지 않는다.  
