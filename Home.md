Welcome to the LEARNED-TODAY wiki!

리터럴이란? 프로그램에서 사용하는 값(상수)

문자 리터럴의 표기법은? 'a' '가'

문자열 리터럴의 표기법은? "abc" "안녕~"

string과 같은 "클래스" 타입을 "레퍼런스" 타입이라고 하는데,
이것을 초기화할때 사용하는 리터럴은?  strong str = null;

자동 타입 변환과 강제(명시적) 타입 변환의 예는? 
float d = 1.5; (1.5는 실수리터럴인데, 실수리터럴은 double 타입으로 처리됨, float는 더 작은 형변환가능)
float d = 1.5f; (이때는 형변환이 이러안지 않고, 그냥 적용되는 것

short s = 10; (얘도 자동 형변환.. 정수리터럴은 기본적으로 int타입인데 int가 short타입으로 형변환된것)

키보드 입력 메소드(정수, 실수, 문자열)?
Scanner sc = new Scanner(System.in)
int n = sc.nextInt();
float f = sc.nextFloat();
String str = sc.next();
sc.close();

증감 연산의 예시
int d = 3;
a = d++;
System.out.println("a=" + a + ", d=" + d);// a = 3, d = 4 
a = ++d;
System.out.println("a=" + a + ", d=" + d); // a = 5, d = 5

if 문, switch문 조건식 차이
if(조건식) //조건식의 결과는 true/false
{

}
else if(조건식)
{

}
switch(식) // 괄호 안에 결괏값에 해당하는 case문을 실행한다
{
case...

}

연습문제 이론




14. 다음을 switch문으로 변경









교재 연습문제 짝수번호를 줌에서
홀수번호는 해당 출판사 사이트에서 제공됨



int i = 10;
while(i++ <100) {
   int one = i % 10;
   int ten = (i % 100)/10;
   if(one == ten) {
      System.out.println(i);
   }


System.out.printj("1~99사이의 정수를 입력하세요 : ");
int input = in.nextInt();

if(input < 10){
   if(input == 3 || input == 6 || input == 9)
      System.out.printIn("박수짝");
   else
      System.out.printIn("박수짝짝");




https://us02web.zoom.us/my/jinseopc?pwd=UFcrRnAvcVZRRTNkajVudVZYenFkdz09

다음시간에는 실습문제 풀던거 마저 풀고 시작
********