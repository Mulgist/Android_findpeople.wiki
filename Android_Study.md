### 스터디 진행 - 이주원

[TOC]    
## 목    차
01. [공부 책](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#%EA%B3%B5%EB%B6%80-%EC%B1%85)
02. [2017-09-03](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-09-03)
03. [2017-09-06](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-09-06)
04. [2017-09-10](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-09-10)
05. [2017-09-11](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-09-11)
06. [2017-09-12](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-09-12)
07. [2017-09-25](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-09-25)
08. [2017-09-29](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-09-29)
09. [2017-10-01](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-10-01)
10. [2017-10-08](https://github.com/Mulgist/Android_findpeople/wiki/Android_Study#2017-10-08)

## 공부 책
1. XML : XML 프로그래밍: 체계적으로 배우는 XML 원리와 응용, 한빛아카데미 (ISBN: 979-11-5664-181-0)
2. 안드로이드: Android Studio를 활용한 안드로이드 프로그래밍, 한빛아카데미 (ISBN: 979-11-5664-248-0)

## 2017-09-03
### XML: Chapter 02 - XML 문법 기초

![20170903-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170903-01.PNG)

[XML 파일 예시]

XML의 구조는 선언부, 데이터(+ 요소, 속성), 주석으로 되어 있다.

1. XML 선언부
XML 선언부는 아래와 같은 서식을 따른다. 선언부 선언 시 version 속성은 필수이며 encoding, standalone은 선택 표현이고 "<?xml"로 시작해야 하며 공백이 있어서는 안된다.

```{.xml}
<?xml version="버전" encoding="문자 코드" standalone="yes / no" ?>
```

2. XML 요소(Element) 및 속성(Attribute)
XML 요소는 XML 문서 내에 데이터를 표현하기 위한 태그 정의와 데이터를 말한다. XML 속성은 정보나 데이터를 표현하기 위한 방법이다.
요소를 만들 때 여는 태그가 있으면 닫는 태그도 있어야 하고 여는 태그는 <요소명>, 닫는 태그는 </요소명> 으로 자세한 것은 아래의 형식을 보자.

```{.xml}
<element1>데이터</element1>
<element2 attribute="속성값">데이터</element2>
<element3 attribute1="속성값" attribute2="속성값">데이터</element3>
```

![20170903-02](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170903-02.PNG)

[안드로이드의 레이아웃 xml 예시 (구조만 보자.)]


3. XML 주석(Comment)
XML 주석은 아래와 같은 형식을 따른다. XML 주석은 XML 선언보다 먼저 사용할 수 없으며 다른 요소의 내부에 사용할 수 없다. 또한 주석 내부에 '--' 무나를 사용할 수 없다.

```{.xml}
<!--Comment-->
```

## 2017-09-06
### XML: Chapter 02 - XML 네임스페이스
XML 네임스페이스(namespace)란 한 문서 내에 중복해서 정의하고 있는 요소나 이름이 충돌하는 것을 해결하고, 각각의 요소명이나 속성명을 정확하게 인식하게 하는 방법이다.

선언은 주로 접두사를 사용하여 선언하며, 이 경우 특정 요소에 대해 xmlns: (XML Name Space) 속성을 사용한다. 형식은 아래와 같다. 이 때, xmlns: 속성의 값은 어떠한 URI형식의 문자열이어야 한다. 주로 해당 요소나 속성에 대한 내용(혹은 XML 스키마)이 들어 있는 URL을 사용하지만 굳이 접속이 가능한 경로를 적지 않아도 된다. 즉, 가상의 URI로 작성할 수도 있다. (ex: http://www.aabbcd.org/xml)

```{.xml}
<prefix_name:element_name xmlns:prefix_name = "URI_Reference">
```

![20170906-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170906-01.PNG)

[XML 네임스페이스를 사용한 예시. 여기에선 "st"와 "pf"라는 이름의 네임스페이스를 선언하여 사용했다.]


### 안드로이드: Chapter 01 - 안드로이드 개발 환경 구축
JDK 8 & Android Studio

### 안드로이드: Chapter 02 - 안드로이드 애플리케이션 만들어보기

Chapter 02에 적혀 있는 내용대로 앱을 간단히 생성해보았다.

안드로이드앱 개발의 간단한 과정은 이렇다.

1. 안드로이드 프로젝트 생성
2. 화면 디자인 및 편집 (*.xml)
3. Java 코드 작성 및 수정 (*.java)
4. 프로젝트 실행 및 결과 확인 (실제 디바이스 or AVD)
5. 정상 작동되면 넘어가고, 아니면 2나 3과정으로 돌아가기 (무한반복...)
6. 안드로이드 애플리케이션 개발 완료

그리고 프로그래밍 도중, ActionBarActivity가 deprecation되어 AppCompactActivity로 수정하길 권유된 것에 대해서 궁금했는데, 안드로이드 스튜디오에서 제공하는 Support Library는 22.1.0 버전까지는 ActionBarActivity를 모든 액티비티의 Base 클래스로 정해줬지만 그 이후 버전부터는 모든 액티비티가 AppCompactActivity를 Base 클래스로 사용하기 때문이라고 한다.

## 2017-09-10

### 안드로이드: Chapter 02 - 안드로이드 애플리케이션 만들어보기

이 챕터의 BaseApp 예제를 작성해보았다. 오늘 위키에서는 BaseApp을 작성하면서 구석구석 모르는 점에 대해서 두서없이 설명한다.

이 책의 예제는 주로 LinearLayout을 사용해서 처음 앱을 생성할 때 나오는 레이아웃인 android.support.constraint.ConstraintLayout (줄여서 ConstraintLayout) 대신에 LinearLayout을 사용하겠다.

![20170910-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170910-01.PNG)

[BaseApp 프로젝트의 activity_main.xml 일부. Button 컴포넌트에 대한 사진이다.]

컴포넌트의 ID를 지정하는 방법은 `android:id="@+id/지정ID"`이다. @은 리소스에서 참조하라는 의미이며 @+는 리소스에 추가하라는 의미이다. 그러므로 android:id="@+id/지정ID" 를 해석해보면 android 네임스페이스의 id 속성은 id라는 리소스에서 참조하되 뒤에 적힌 지정ID를 id 리소스에 추가하라는 뜻이 된다.

다른 문구로 android:text="@string/strBtn1" 도 있는데 이를 해석해보면 android 네임스페이스의 text 속성은 string이라는 리소스의 strBtn1 요소를 참조한다는 뜻이다. 이 경우 +가 없으니 존재하는 요소를 참조해야 하는데 만일 string 리소스에 strBtn1 요소가 없다면 오류가 발생한다. 다음과 같이 string 리소스(res/values/strings.xml)에 다음과 같은 데이터가 있어야 오류가 나지 않는다.

![20170910-02](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170910-02.PNG)

[BaseApp 프로젝트의 strings.xml]



컴포넌트를 사용하기 위해서는 Java 코드에서 수정을 해야 하는데 Java 코드에서 접근하기 위해서 컴포넌트에 대한 멤버변수를 하나 만든다. 그 다음 그 변수에 findViewById() 메서드를 사용하여 xml 파일과 변수를 연결시킨다. 단순히 findViewById()만 쓰면 자료형이 다르기 때문에 해당 컴포넌트 자료형으로 형변환을 해 주어야 한다.

![20170910-03](https://raw.githubusercontent.com/Jaram2017/android-findpeople/JuWon/Wiki_Images/20170910-03.PNG)

[BaseApp 프로젝트의 MainActivity.java]

다음은 그 컴포넌트에 클리할 시 발동할 이벤트에 대해 정의하는 코드이다. 형식은 이렇다.

```{.java}
컴포넌트.set이벤트리스너(new View.이벤트리스너() {@Override public void 오버라이드 메서드(View 뷰) { 동작할 코드 }});
```

사진을 보면서 설명하겠다. 버튼을 클릭했을 때 작동하는 클래스를 익명 내부 클래스로 정의했다. onClick() 메서드는 버튼을 클릭했을 때 실제로 작동하는 오버라이드된 메서드로, 이 내부에 버튼을 클릭할 때 작동하는 코드를 작성하면 된다.

![20170910-04](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170910-04.PNG)

[MainActivity.java의 Toast]

이 때, 작동하는 코드는 Toast.makeText() 인데 이는 화면에서 잠깐 나타나는 메시지를 나오게 해주는 메서드이다. 이 코드가 작동되면 이러한 화면이 나온다.

![20170910-05](https://raw.githubusercontent.com/Jaram2017/android-findpeople/JuWon/Wiki_Images/20170910-05.PNG)

[실제 안드로이드 앱 상에서 나타나는 토스트 메시지]

Toast.makeText() 의 형식은 이렇다.

```{.java}
Toast.makeText(getApplicationContext(), 출력할 메시지 내용, 짧게(Toast.LENGTH_SHORT) or 길게(Toast.LENGTH_LONG) 나타내기).show();
```

getApplicationContext() 메서드는 현재 애플리케이션의 컨텍스트를 가져오는 메서드이다.

![20170910-06](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170910-06.PNG)

[BaseApp 프로젝트의 R.java]

그리고 findViewById(R.id.button1) 에서 "R"이 무엇을 뜻하는지 간단히 설명하겠다. "R"은 하나의 클래스이며 레이아웃 파일(예: activity_main.xml), strings.xml에 들어있는 문자열, 버튼 등의 id, 이미지 파일의 id 등은 모드두 "R 클래스"에 자동으로 등록된다. 전에 strings.xml에 한 문자열도 R.string.strBtn1으로 접근할 수 있다. R.java에 등록된 것은 모두 자동으로 등록되며, 각각 고유의 16진수 상수를 정의해주는데 "절대" 직접 수정하면 안 된다.

## 2017-09-11

### 안드로이드: Chapter 02 - 문제풀이1

오늘은 Chapter 2의 직접 풀어보기 2-3에 있는 FourButton 앱 만들기 문제를 풀어보았다. 문제를 간단히 설명하면 MainActivity에 버튼 4개를 넣고 각각의 배경을 다르게 한 다음 기능을 넣는 것이다.

9월 10일 예제를 이해했다면 그 코드의 형식을 그대로 이용해 제작할 수 있다. 다만 몇몇의 새로운 내용이 있다.

하나는 버튼 배치에 관한 것이다. xml에 단순히 버튼만 4개를 넣는다면 그 4개의 버튼이 같은 위치에 배치돼 전부 겹치게 된다. 이럴 때에는 버튼의 상위 요소인 LinearLayout에 속성을 하나 넣어야 한다. android:orientation이란 속성이다. 이 속성을 이용하여 가로로 차례로 배치할지, 세로로 차례로 배치할지 정하게 된다. 이 문제에는 버튼을 세로로 배치할 것이므로 android:orientation="vertical"이라는 값을 넣었다. (가로는 "horizontal"이다.)

그리고 다른 하나는 버튼 배경설정인데, 책에서는 버튼의 배경색을 Java코드에서 변경하라 했지만, Java 코드에서 디자인을 설정하면 코드가 지저분해 보이므로(내 의견.) xml에서 수정하려고 해보았으나, android:backround="@color/red" 처럼 되어야 하는데 되지 않았다. 자세히 알아보니 values/colors.xml에 red나 blue 등의 정보가 없었던 것. 그래서 컬러 xml 데이터를 구해서 사용했다.아래는 인터넷에서 구해온 컬러 정보가 담긴 링크이다. xml에서 색을 수정하고 싶다면 이 데이터를 colors.xml에 넣어라.

https://stackoverflow.com/questions/3769762/web-colors-in-an-android-color-xml-resource-file

![20170911-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170911-01.PNG)

[colors.xml의 데이터 일부]

![20170911-02](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170911-02.jpg)

[FourButton 앱의 스크린샷]

## 2017-09-12
### 안드로이드: Chapter 02 - 문제풀이2

오늘도 어제와 같이 Chapter 2의 연습문제의 7번 문제에 나오는 앱을 만들어보았다. 문제의 내용은 대충 말하자면 EditText, Button, Radio, ImageView 들을 넣고 기능을 수행하는 앱이다. 이번에 나오는 새로운 내용은 EditText와 라디오 버튼을 바꿀 때 마다 이미지가 바뀐다는 것.

EditText(쉽다.), 라디오 버튼 바꿀 시 이미지 바뀌는 것 빼고는 전부 전에서 했던 것들을 그대로 활용해서 만들 수 있다.

라디오와 이미지에 대한 Java 코드를 설명하겠다.

라디오에 대해 클릭한 항목이 바뀌면 동작하는 기능은 라디오버튼 각각에 이벤트 리스너를 장착하는 것보다는 그 상위 요소인 라디오그룹에 이벤트 리스너를 장착하는 것이 효율적이다. 이때 사용하는 이벤트 리스너는 setOnCheckedChangeListener이다. 그리고 파라미터로 들어가는 문구는 View.OnCheckedChangeListener()가 아니라(존재하지 않는다.) RadioGroup.OnCheckedChangeListener()이어야 한다. 

내부에 오버라이드되는 메서드는 onCheckedChanged(RadioGroup group, int checkedId)이고 checkedId는 xml에서 라디오버튼마다 부여한 id값을 말한다. 이 것을 가지고 이제 switch문을 이용하여 해당 항목으로 눌릴 경우 그 코드로 이동해 각자의 기능을 수행하게 된다.

![20170912-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170912-01.PNG)

[RadioGroup의 이벤트 리스너를 사용한 Java 코드]

그리고 이미지 뷰의 이미지를 바꾸는 코드는 imageView.setImageResource(R.drawable.파일이름); 이다.

![20170912-02](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170912-02.png)

[연습문제 4-2의 스크린샷]

## 2017-09-25

### 성학이가 시킨 앱 1 제작

성학이가 첫 번째로 시킨 앱을 제작했다.    
앱은 원래 버튼으로 만들어진 것이지만 내가 만들때는 ListView인줄 알고 그것으로 제작했다.    
이참에 여기서 ListView로 만드는 방법과 이 앱을 만들면서 내가 격은 문제에 대하여 설명하겠다.

#### ListView
ListView는 말 그대로 목록을 보여주는 요소로, 예를 들어 주소록에 있는 사람들을 둘러보거나 내가 보는 이메일들을 둘러보거나 할 때 쓰인다. 여기서 하나 특이한 것이 있는데 여태 제작했던 Button, EditText 등과 다르게 완전히 xml로 레이아웃 구성을 못한다. 무슨 뜻이냐면 xml로는 ListView가 그 리스트 안에 있는 Item을 만들 수 없다. 그러니까 xml로는 ListView의 틀만 만들 수 있다는 것이다. ListView를 완전히 만들기 위해선 java에서 ListView에 들어갈 아이템에 대한 배열이 필요하다.

ListView를 만들기 위한 과정을 간략히 써 보면    
1. xml로 ListView의 틀(위치, 크기 등)을 구성한다.
2. java로 넘어가서 ListView와 아이템 배열인 ArrayAdapter를 새로 선언한다.
3. ListView 객체에는 xml의 ListView와 연결시키고 ListView.setAdapter()로 아이템 배열을 연결시킨다.
4. ArrayAdapter에서 ArrayAdapter.add()를 사용하여 아이템을 만든다. (3번과 4번은 바꿔도 된다.)

이렇게 하면 ListView 생성을 할 수 있다.

![20170928-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170928-01.png)    
[ListView에 대한 xml 코드] 

![20170928-02](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170928-02.png)    
[ListView에 대한 java코드]

![20170925-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170925-01.jpg)    
[성학이가 시킨 앱 1의 스크린샷]

### 안드로이드: Chapter 03 - 안드로이드를 위한 Java 문법

오늘은 Java도 복습할 겸 안드로이드에 필요한 Java 문법을 알아보았다.    
기본적으로 쓰이는 Java 문법은 if문, switch문, 배열, for문, 전역변수, 클래스, 상속 등이 있고,    
좀 더 심화된 내용으로는 예외 처리, 메소드 오버로딩, 정적(static) 구성 요소, 추상 클래스 및 추상 메소드, 메소드 오버라이딩, 다형성, 인터페이스 등이 있다.    
여기서는 심화내용을 주로 설명하겠다.

### 예외 처리

예외 처리는 Java 프로그램 실행 중에 발생하는 오류를 감지해 오류가 나면 지정된 코드를 실행하게 해 주는 기능이다. 이를 이용하면 Java 프로그램을 견고하게 만들어주는데 큰 힘이 된다. 구조는 ```{.java}try {} catch(Exception e) {}``` 로, try에는 본래 실행할 코드를 넣고, catch에서의 매개 변수에는 try 내에서 발생할 만한 Exception 유형을 클래스로 한 e 객체를 적고, catch() 안에는 오류(Exception) 발생 시 수행할 코드를 적는다.    
예시를 들면    
```{.java}
try {
    System.out.println(num1 / num2);
} catch(java.lang.ArithmeticException e) {
    System.out.println("계산에 문제가 있습니다.");
}
```    
이렇게 작성하면 된다.

### 메소드 오버로딩

메소드 오버로딩(Overloading)이란 클래스 내에서 메소드의 이름이 같아도 매개변수의 개수나 자료형만 다르면 여러 개의 선언이 가능한 기능이다. 예를 들면    
```{.java}
Car(int speed) {
    this.speed = speed;
}
Car() {
}
```    
과 같이 동시에 같은 이름의 메소드를 선언이 가능하다.

### 정적 구성 요소

정적 구성 요소, 정적 필드란 인스턴스를 생성하지 않고 클래스 자체에서 사용되는 변수나 메소드를 말한다. 정적 필드를 만들기 위해서는 변수나 메소드 앞에 static 키워드를 붙인다. 정적 메소드는 인스턴스 없이 "클래스명.메소드명()"으로 호출해서 사용할 수 있다.    
선언은 예를 들어    
```{.java}
staitc int carCount = 0;
static int currentCarCount() {
    return carCount;
}
```     
처럼 선언하면 된다.

### 추상 클래스 및 추상 메소드

추상(abstract) 클래스는 인스턴스화(클래스로 인스턴스를 생성하는 것)를 금지하는 클래스를 말한다. 추상 클래스로 지정하기 위해서는 간단히 클래스 앞에 키워드 abstract를 써 주면 된다.    
추상 메소드는 메소드 본체가 없는 메소드를 만한다. 이것도 추상 클래스와 마찬가지로 메소드 앞에 abstract 키워드를 써 준다. 또한 추상 메소드를 포함하는 클래스는 추상 클래스로 지정해야 한다.    
이렇게 추상으로 사용하는 이유는 추상 메소드로 선언해놓고 추상 클래스를 상속받은 후에, 반드시 "오버라이드"해서 사용하기 위함이다.

### 다형성

다형성(polymorphism)은 클래스 변수에 자신의 서브 클래스에서 생성한 인스턴스도 대입할 수 있는 것을 말한다. 클래스 변수의 다형성을 이용하면 하나의 변수에 여러 종류의 인스턴스를 대입할 수 있다.
예를 들어 Animal이란 클래스에 Tiger와 Eagle 클래스가 선언되어있다고 가정해보자.    
```{.java}
Animal animal;

animal = new Tiger();
animal.move(); // 네 발로 이동함

animal = new Eagle();
animal.move(); // 날개로 이동함
```    
이와 같이 사용이 가능하다.

### 인터페이스

인터페이스(Interface)는 추상 클래스와 조금 비슷한 성격을 갖는다. 인터페이스는 class 키워드 대신에 interface 키워드를 사용해 저의하고, 내부에는 추상 메소드를 선언한다. 또한 클래스에서 인터페이스를 받아서 완성할 때 extends 키워드 대신 implements 키워드를 사용해야 한다. 그래서 인터페이스는 "상속받는다"라고 하지 않고 "구현한다"라고 한다.    
예를 들어
```{.java}

interface iAnimal() {
    abstract void eat();
}

static clas iCat implements iAnimal() {
    @Override
    public void eat() {
        System.out.println("생선을 좋아한다.");
    }
}
```    
이런 식으로 사용할 수 있다.

## 2017-09-29

### 성학이가 시킨 앱 2 제작

성학이가 두 번째로 시킨 앱을 제작했다.    
이번 앱은 LinearLayout을 많이 사용한다. 레이아웃 배치 상 세로 방향으로 배치할 곳과 가로 방향으로 배치할 곳이 섞여 있어 그럴 수밖에 없으며 LinearLayout 안에 LinearLayout, 또 그 안에 LinearLayout을 넣어서 배치를 했다.    
여기서 중요한 것은 왼쪽과 오른쪽, 위와 아래의 배치 비율인데, 이를 조정하기 편한 방법이 있다.

먼저 안에 들어갈 요소를 넣은 다음 너비/높이를 같게 만든다. (wrap_content나 적절한 너비/높이로 부모 영역을 다 채울 수 없으면 너비/높이를 0px나 match_parent 둘중 하나로 통일해서 설정한다.) 그 다음, 요소의 weight 값을 조정한다. 예를 들어 android:layout_weight="1" 이런 식으로 속성값을 추가한다. 값으로는 숫자가 들어가는데 각 요소의 weight 숫자값을 비교하여 비율을 정한다. 숫자가 작을수록 더 큰 비율을 차지할 수 있다. 물론 weight 값을 비교했는데 같은 값이라면 서로 같은 비율을 차지하게 된다.    
이 앱에서는 먼저 위와 아래의 LinearLayout 간에 weight를 조절했고 두 번째로 윗 LinearLayout의 왼쪽과 오른쪽 LinearLayout 간에 weight를 조절했다. 마지막으로 아래의 LinearLayout에 있는 Button 3개도 서로 같은 크기여야 할 필요가 있어서 weight를 조절했다(같은 값으로).

왼쪽 LinearLayout은 저번 앱에선는 ListView였지만 이번에는 버튼으로 구성했다. 왼쪽 LinearLayout의 배경은 안드로이드 스튜디오에서 미리 준 색상 중 하나인 colorAccent로 설정했다. 왼쪽 LinearLayout의 버튼에는 저번에 FourButton앱의 colors.xml을 가져와 White로 설정했다. 오른쪽 LinearLayout의 버튼의 색상은 Gray, 아래 LinearLayout의 버튼의 색상은 없다.    
더 자세한 것은 코드를 보면 된다.

![20170929-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20170929-01.jpg)    
[성학이가 시킨 앱 2의 스크린샷]

## 2017-10-01

### 안드로이드: Chapter 04- 기본 위젯 익히기

이 챕터에서는 뷰가 무엇인지, 기본적으로 위젯을 어떻게 다뤄야 할지 배우게 된다.

#### 용어 정리
저번에 Button, EditText 같은 것을 "컴포넌트" 등으로 일관성 없게 적은 적이 있다. 여기서는 정확한 용어가 무엇인지 알려주니 일단 용어정리부터 하자.
* 위젯: Button, TextView 등의 눈에 보이는 요소
* 레이아웃: LinearLayout, RelativeLayout 등의 위젯을 담는 틀
* 뷰 컨테이너: ListView, GridView 등의 레이아웃이라고 부르지는 않지만 다른 뷰를 포함하는 것

앞으로는 이런 설명을 할 때 이 용어를 사용하도록 하겠다.

#### id 속성
id 속성에 대해서는 일단 [2017-09-10](https://github.com/Jaram2017/android-findpeople/wiki/Android_JUWON#2017-09-10) 에 나와있으니 읽어보면 된다. Button, RadioButton, Checkbox 등의 위젯은 일반적으로 클릭 혹은 터치했을 때 어떤 동작을 하기 위한 것이므로 id를 지정해준다. 하지만 클릭이나 터치를 해도 아무 동작이 필요 없는 글자(TextView)나 배경 이미지(ImageView) 등은 굳이 id속성을 지정할 필요는 없다(때에 따라 필요할 순 있겠지만...).

#### 속성 소개
각종 위젯(xml의 요소)에 사용하는 속성들에 대해 정확히 설명하도록 하겠다. 앞서 자주 사용한 layout_width, background 등등 익숙한 용어들이 나온다.
* layout_width, layout_height: 각각 위젯의 폭(width)과 높이(height)를 나타낸다. 대체적으로 match_parent와 wrap_content를 쓰나 직접 길이를 지정할 수 있다. 단위는 픽셀(px), 인치(in), 밀리미터(mm), 포인트(pt), 해상도 비(dp), 밀도에 독립적인 화소(dip), 선호하는 폰트 크기에 기초한 스케일된 픽셀(sp)를 쓸 수 있다.
  * match_parant: 자신의 부모(대개는 레이아웃)에 폭이나 높이를 맞춘다. fill_parent(Android 2.1 이하)와 같은 의미이다.
  * wrap_content: 자신의 폭이나 높이를 자신 안의 글자가 꼭 들어갈 정도로만 설정한다.
* background: 위젯의 색상을 설정한다. 주로 16진수형(#RRGGBB)으로 지정한다. 이전 예제에서처럼 colors.xml에서 색상값을 저장해두고 사용할 수 있다.
* padding: 레이아웃/위젯의 경계선으로부터 레이아웃/위젯 안의 요소(위젯 또는 글자)가 떨어지도록 설정할 수 있다. 상위 레이아웃/위젯에 속성을 부여하며 치수는 직접 지정해야 하고 단위는 layout_width에서처럼 사용할 수 있다. 예를 들어 이렇게 사용한다.
```{.xml}
<LinearLayout
    ......
    android:padding="30dp">
    <TextView ...... />
    <EditText ...... />
</LinearLayout>
```
이 예는 레이아웃에서 안의 위젯들을 떨어뜨리는 예이지만 padding을 이용해서 위젯에서 안의 글자들을 떨어뜨리는 것도 만들 수 있다.
* layout_margin: 위젯과 위젯 사이에 여유를 둘 때 사용한다. padding과 비슷하지만 layout_margin은 자신과 부모 레이아웃이나 위젯과의 간격이나 주위의 다른 위젯과의 간격을 지정한다. 그래서 layout_margin은 각 위젯의 속성으로 지정한다. 예를 들어 이렇게 사용한다.
```{.xml}
<LinearLayout
    ......>
    <TextView 
        ......
        android:layout_margin="20dp" />
    <EditText 
        ...... 
        android:layout_margin="20dp" />
</LinearLayout>
```
* visibility: 위젯을 보일 것인지 아닌지 여부를 결정한다. 세 가지 값을 사용할 수 있다. 
  * visible: 기본값으로 보이는 상태를 의미한다.
  * invisible: 안 보이는 상태를 의미한다. 하지만 안 보일 뿐이지 자리는 차지하고 있다.
  * gone: 안 보이는 상태를 의미한다. 그리고 자신의 자리까지 다른 위젯에 내어준다. (완전히 사라지는 꼴)
* enabled: 위젯의 동작 여부를 결정한다. true/false값으로 결정한다. false로 지정 시 화면에는 사용할 수 없는 듯한 색으로 변한다.
* clickable: 클릭이나 터치의 동작 여부를 결정한다. true/false값으로 결정한다. false로 지정 시 화면에는 정상적으로 나타나지만 클릭이 되지 않는다.
* rotation: 위젯을 회전시켜서 출력한다. 값은 각도로 지정한다. 단위는 없으며 숫자로만 사용하고 도(degree)로 인식한다. 방향은 시계방향이다.

이것을 활용하여 직접 풀어보기 4-2(Example4-2)를 제작해보았다.    
문제는 버튼, 텍스트뷰, 에디트텍스트, 버튼을 차례로 지정하고 앞에서 배운 다양한 속성을 지정해보는 문제이다.    
나는 책에 나와있는 문제의 결과화면과 다르게 버튼과 에디트텍스트에 회전 속성을 부여해 보기로 했다.

![20171001-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20171001-01.jpg)    
[Example4-2의 스크린샷]

## 2017-10-08

### 안드로이드: Chapter 04- 기본 위젯 익히기

저번에 진행한 내용에 이어서 설명하도록 하겠다.    
이번에는 위젯, 컨테이너 뷰별로 내용을 TextView, Button, EditText, CheckBox, Switch, ToggleButton, RadioButton, RadioGroup, ImageView, ImageButton 순으로 다룬다. 그리고 이것들을 이용해 Java에서 프로그램으로서 활용하는 것 등을 다룬다.

* TextView: 간단히 텍스트를 나타내는 위젯이다. 여기서 중요한 것은 TextView 자체가 아니라 TextView에서 사용되는 텍스트 관련 속성들이다. 텍스트 관련 속성들은 TextView뿐만 아니라 EditText, CheckBox, RadioButton 등의 텍스트를 사용하는 위젯들에서도 이 속성을 텍스트에 적용할 수 있다. 다음 하위 항목들은 텍스트 관련 속성들이다.
  * text: 위젯에 나타나는 문자열을 표현한다. "문자열" 형식으로 값을 직접 입력하거나 "@string/변수명" 형식으로 지정한 후에 strings.xml 파일에 지정할 수 있다. 그리고 안드로이드 스튜디오에서 앱 제작시 직접 문자열로 작성하는것보다 @string을 이용하는 것을 권장하는데, 이는 strings.xml만 수정하면 다른 언어로도 앱을 쉽게 변환이 가능하기 때문이라고 한다.
  * textColor: 글자의 색상을 지정한다. 지정값 형식은 전에 설명했던 background 속성과 같다.
  * textSize: 글자의 크기를 지정한다. 단위로는 pt, sp를 쓸 수 있다. (나머지 단위는 전부 권장사항 아님.)
  * typeface: 글자의 글꼴을 지정한다. 값으로 sans, serif, monospace 등을 설정할 수 있고 기본값은 normal이다.
  * textStyle: 글자의 스타일을 지정한다. 값으로 bold(두껍게), italic(기울여서), bold|italic(굵게+기울여서) 등을 설정할 수 있고 기본값은 normal이다.
  * singleLine: 글이 길어 줄이 넘어갈 경우 강제로 한 줄까지만 출력하고 문자열의 맨뒤에 "..."을 표시한다. 값으로 true와 false를 설정할 수 있으며, 디폴트는 false이다.

기본적으로는 XML에 위젯의 속성을 설정하지만 프로그램 실행 중에 모양을 바꾸거나 하고 싶을땐 Java 코드로 위젯 속성을 설정할 수 있다. Java코드에서 위젯 객체를 만들고 XML 객체에 위젯을 대입한 다음 `widget.setTextColor(Color.RED)` 처럼 설정한다. 메소드 이름은 보통 속성명 앞에 "set"을 붙여놓은 형태이고 매개변수는 속성값(문자열 또는 해당 객체의 멤버)으로 사용한다. 예를 들어 XML에서 TextView를 이렇게 작성했다고 해 보자.
```{.xml}
<!-- #00FF00은 Green이다. -->
<TextView
    android:id="+@id/textView"
    android:typeface="serif"
    android:textColor="#00FF00"
    android:singleLine="true"
    android:text="이것은 TextView입니다." />
```
를 XML은 단순히 id만 지정하고 나머지는 Java 코드에서 설정한다고 하면
```{.xml}
<!-- XML 코드 -->
<TextView
    android:id="+@id/textView" />
```
```{.java}
// Java 코드
Textview textView;
textView = (TextView)findViewById(R.id.textView);

textView.setColor(Color.GREEN);
textView.setTypeface(Typeface.SERIF);
textView.setSingleLine(true);
textView.setText("이것은 TextView입니다.");
```
이렇게 XML에서 했던 것처럼 똑같이 구현할 수 있다.

  * Button: 버튼 위젯이다. Button에서는 버튼을 클릭하는 이벤트를 가장 많이 사용한다.
  * EditText: 이 위젯은 값을 입력받은 후에 해당 값을 Java 코드에서 가져와서 사용하는 용도로 쓰인다. EditText에서 입력한 값을 가져올려면 Java 코드에서 해당 EditText객체에 getText() 메소드를 사용하면 된다. `editText.getText()`처럼 사용한다. 하지만 이것만으로 정상적으로 활용하기 힘들다. 반환형이 통상적으로 사용하는 것과는 다르기 때문이다. 그래서 일반적으로 반환값을 string으로 변환시킨다. toString() 메소드를 사용하면 값이 string으로 변환되어 반환된다.

중간에 예제로 나온 예제 4-3(간단 계산기)를 제작해보았다.    
간단히 숫자 2개를 입력받아 더하기, 빼기, 곱하기, 나누기, 나머지 연산을 하고 그 값을 맨 밑에 표시하는 앱이다. 그래서 EditText 2개, Button 5개, TextView 1개가 필요하다.

![20171008-01](https://raw.githubusercontent.com/Jaram2017/Android_findpeople/JuWon/Wiki_Images/20171008-01.jpg)    
[Example4-3의 스크린샷]
