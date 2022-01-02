# iOS 개발자 면접 질문 리스트
_update : 2020.02.22_

* 소프트웨어 디자인 패턴, 딜리게이트 패턴
  - 싱글톤 파사드 옵저버 딜리게이트 팩토리

* 아키텍처에 대한 이해, 사용 이유
  - mvc mvvm vip mvp 등등

* 의존성 주입 vs 의존성 역전
* objc 할 줄 아나, c언어 해봤냐
* 알고리즘 문제
  - 자료구조 (linked list, 해쉬)
  - 시간 복잡도 계산하기
  - 특정 상황 제시 & 어떤 알고리즘 사용?
  - 이진탐색, tree btree binarytree
  - 퀵소트 최악의 경우(피벗 기준점을 잘못 선정한 경우, 역순 정렬 등등)
  - class 와 struct 차이

* 개발 질문
  - process & thread
  - pop(프로토콜 지향), oop(객체 지향)
  - 선언형 프로그래밍
  - observer VS proxy
  - template
  - 값과 참조의 차이
  - 메모리 최적화 방법, 메모리 leak 확인 방법

* GCD (Grand Central Dispath)
  - 실제로 해야할 Task를 담아두면 선택된 스레드에서 실행을 해주는 역할을 합니다.

* 라이브러리의 내부적 동작
* https / http
  - HTTP는 암호화가 전혀 되어 있지 않은 프로토콜
* RESTful

* swift 는 어떤 언어라 생각하는가
  - swift 에서 pop 관점으로 바라봤을 때 어떤 특징이 녹아있는가
  - rxSwift
  - layoutifneed 랑 setneedslayout 차이
  - optional 내부 구조
  - ARC (강한 순환 참조)
  - : ARC의 한 가지 단점은 두 개의 객체가 상호 참조하는 경우와 같은 강한 순환 참조가 만들어 질 수 있다는 점입니다. 이렇게 되면 이 순환 참조에 연관된 객체들은 레퍼런스 카운트가 0에 도달하지 않게 되고 결국 메모리 누수가 발생하게 됨.
  - Life cycle 나올 수도 있음
* 아키텍처
  - viper , vip
* protocol 무엇인지
  - 사용 방법
  - 장점
  - 프로토콜 지향 프로그래밍이란
* 손코딩 - 최적화, 조합, Dfs