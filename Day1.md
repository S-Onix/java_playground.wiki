## 자바 복습 및 정리
1. github 연동 
 - 저장소 생성
2. Markdown 문법 사용

> 인용문

```
public class HelloWorld{
    public static void main(String[] args){
        System.out.println("hello World");
    }
}
```


## github 연결 / 이클립스 코드를 github에 commit 하기

crit + n : 파일생성

github에 존재하는 저장소와 eclipse 내에 있는 저장소를 동기화 하는 과정

project 우클릭 -> Team -> shared project -> [use or -- ] 메뉴 선택
 -> create Repository -> finish

### eclipse 내에 로컬 저장소에 저장
1. project 우클릭 -> Team -> add to index
2. project 우클릭 -> Team -> commit

### 로컬에 저장된 소스코드를 github에 저장
1. project 우클릭 -> Team -> Push Branch 'master'
2. URI에 github 저장소 입력
3. github userId, Password 입력