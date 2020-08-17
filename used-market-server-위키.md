* **기술 블로그** <br/>
https://junshock5.tistory.com/category/used-market-server%20Project 
* **이슈**
1. **다중 서버 환경에서 Session 공유 방법**<br/>https://junshock5.tistory.com/84?category=875035
2. **mybatis 연동을 통한 중고물품 정렬및 검색 구현하기**<br/>https://junshock5.tistory.com/84?category=875035
3. **REST API 정의와 중고거래 사이트에 적용하기**<br/>https://junshock5.tistory.com/107?category=875035
4. **각종 Http Status값은 어떻게 설정해야 할까?**<br/>https://junshock5.tistory.com/84?category=875035
5. **swagger 연동을 통한 자동 API 문서 생성하기**<br/>https://junshock5.tistory.com/84?category=875035
6. **로그인 확인 코드 AOP 적용하기**<br/>https://junshock5.tistory.com/84?category=875035
7. **Log4j2 Logback Log4j 차이 및 적용하기**<br/>https://junshock5.tistory.com/124?category=875035
8. **jenkins CI 적용하기**<br/>https://junshock5.tistory.com/84?category=875035
9. **대용량 트래픽 게시글 검색시 캐싱 적용하기**<br/>https://junshock5.tistory.com/105?category=875035
10. **웹소켓을 이용한 1:1 채팅 구현하기**<br/>https://junshock5.tistory.com/106?category=875035
11. **junit을 이용한 테스트 코드 작성하기**<br/>https://junshock5.tistory.com/84?category=875035
* **젠킨스** <br/>
http://ec2-15-164-169-170.ap-northeast-2.compute.amazonaws.com:8080/jenkins
* **코드 컨벤션**
Naming Convention
식별자 명명 규칙

|ID|기본규칙|추가규칙|예시|
|------|---|---|---|
|테스트1|테스트2|테스트3|테스트4|
|테스트1|테스트2|테스트3|테스트4|
|테스트1|테스트2|테스트3|테스트4|

ID   기본규칙   추가규칙   예시
클래스   PascalCase   
public class MyClass {}
구조체   PascalCase   
public struct MyStruct {}
인터페이스   PascalCase   (Prefix)I   Interface IMyInterface {}
네임스페이스   PascalCase   
namespace System.Security {}
열거형   PascalCase   
public enum FileMode {}
메소드   PascalCase   
public string ToString();
프로퍼티   PascalCase   
public string PhoneNumber { get; }
이벤트   PascalCase   
public event EventHandler Exited;
전역변수   CamelCase   
private int age;
지역변수   CamelCase   
int age;
파라메터   CamelCase   
public void Call(string phoneNumber)
상수   UpperCase   SnakeCase   public const int BUFFER_SIZE


기타 명명 규칙
사용 지양
약어사용
사용 금지
밑줄
하이픈
특수문자
헝가리안표기법
예약어 (ex) int)

연결되는 문장은 동사+명사 형태로 만든다.
ex)ProcessRun(X) -> RunProcess(O)


boolean 타입 반환을 위한 매서드나 프로퍼티는 앞에 Is~ or Has~ 를 붙힌다.
ex) bool IsTrue()


대부분의 복합 용어는 대문자 표시를 위해 단일 단어로 취급한다.

ref : C# msdn 일반 명명 규칙, C# msdn 대소문자 표기법, C# 명명 규칙 정리 git repo 

* **커밋 메세지 규칙**
커밋 메시지 작성법: https://meetup.toast.com/posts/106