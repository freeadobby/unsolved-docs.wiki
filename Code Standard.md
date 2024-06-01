# Code Standard for 'Unsolved'
Giyu Kim <br>
2024.06.01

## Basic Principle
1. 가독을 최우선으로 한다 -> 코드가 레퍼런스 문서를 대신할 수 있어야한다
2. 예외가 발생하였을 경우 최대한 빨리 assert 또는 오류가 발생하도록 코드를 작성한다
3. 함수는 최대한 빨리 종료한다
4. 일반적인 경우에서 IDE의 자동 서식에 따른다 (Indent 설정은 4로한다)

## Nomenclature
0. Principle
    - UnderScore(_)로 시작하는 모든 스코프에서 지양한다
    - 반복문 등에서 사용하는 임시 지역 변수 이외 명칭은 줄임말을 사용하지 않는다
        - 단 ID, PW 등 일반적인 줄임말은 예외로 한다
        - 줄임말은 모두 대문자로 표기한다
    - 값을 반환하는 함수 또는 메서드의 이름은 무엇을 반환하는지 알 수 있게 짓는다
    
1. Class
<br> : Pascal Case를 따른다
    ```
    class CodeStandardClass { }
    ```

2. Function / Method
<br> : 동사-명사 형태로 Camel Case를 따른다
    ```
    private void setCodeStandardFunction ();
    public int getCodeStandardFunction ();
    ```
    다음에 경우 동사 부분에 경우 정해진 단어를 사용한다
    - get : O(1) 이하의 시간복잡도를 가지는 어떤 값을 가져오기 위한 기능의 메서드 (ex. 필드 리턴)
    - load : O(1) 초과의 시간복잡도를 가지는 어떤 값을 가져오기 위한 기능의 메서드
    - set : 필드의 값을 설정하기 위한 메서드
    - equal : boolean 값을 반환하는 값을 비교하는 메서드
    - is : boolean 형태의 변수를 리턴하는 메서드, O(n) 이하의 시간복잡도를 가지는 값을 비교하거나 확인하는 메서드

3. Variable
<br> : 다음 두 가지 형태를 따른다
    <br> a. Camel Case
    ```
    int codeStandardVariableInteger;
    ```
    b. Snake Case
    ```
    String code_standard_variable_string;
    ```
    - boolean형 변수는 is를 변수명 앞에 표기한다
        ```
        boolean isCodeStandard;
        ```

## Addition
- 모든 메서드와 필드 변수는 접근제한자를 표기한다
- 클래스 필드 변수에 접근할 때는 항상 setter와 getter 형태 메서드 사용한다
    - 필드 변수는 가능한한 private으로 선언한다
    ```
    class CodeStandardClass {
        private String name;

        public getName () { return name; }
        public setName (String name) { this.name = name; } 
    }
    ```
- @override Annotation final 키워드는 생략하지 않는다
- 메서드의 인자의 개수가 5개를 넘어갈 경우 인스턴스화 한다
- 클래스 안에서 필드와 메서드의 등장 순서는 다음을 따른다
    1. 필드
    2. 생성자
    3. 메소드
    - 각각의 항목의 접근제한자는 다음 순서로 배치한다
        1. private
        2. default
        3. protected
        4. public
    - final abstract static 등은 자유롭게 배치한다
- switch~case 구문 뒤에는 항상 default: 를 넣는다

