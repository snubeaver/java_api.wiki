# 1. ArrayL냐t 

Java에서 기본적으로 제공되는 util 패키지에는 코딩에서 툴로 이용할 수 있는 강력한 클라스들이 존재한다.

그 중 ArrayList 클라스는 우리가 일반적으로 알고 있는 array를 활용한 

여러 implement들을 간단하고 효율적으로 사용할 수 있게 해준다. 

API 사용기의 처음으로 이 ArrayList 클라스를 고른 것은 그만큼 내가 많이 사용하는 것이기 때문이다.

그렇다면 ArrayList의 어떠한 method들이 사용하기 좋으며 

또 어떤 클라스와 함께 사용하면 좋을지 알아보자.

( java.util.ArrayList docs: https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html )



## 1) ArrayList import 하기

기본적으로 ArrayList는 java.util 패키지 안에 존재한다. 

`import java.util.ArrayList;`

이렇게 ArrayList를 불러올 수 있다.


## 2) ArrayList Construct하기 ( Initialize 하기 )

ArrayList는 기본적으로 list의 자료구조를 상속한다. 앞서 링크되어 있는 Oracle의 java docs를 보면 

ArrayList는 AbstractList를 상속받는 클라스이다. AbstractList는 자바에서 List를 구현하는 기본 클라스이다.

따라서 ArrayList는 array와 비슷한 성질을 갖고 있지만 기본적으로는 Linked list에 가까운 구조이다.

그러므로 ArrayList는 Linked list와 같이 node를 갖게 되는데 이 node는 array의 한 칸이라고 생각할 수 있다.

node는 object 상태로 존재하게 되어 java의 Vector같이 어떠한 data type도 갖을 수 있다.

따라서 construct 단계에서 generic을 설정하지 않는다면 object형태로 자료를 받게 되며 자료를 뱉어 낼 때에도

object로 뱉어내기 때문에 사용하기 전 별도의 casting이 필요하게 된다. 이 과정은 이후에 별도의 예시를 통해 알아보자.


ArrayList의 선언은 다음과 같이 할 수 있다.

`ArrayList arr_list = new ArrayList();`
`ArrayList<Integer> arr_list = new ArrayList<Integer>();`
`ArrayList arr_list = new ArrayList( 5 );`

가장 많이 사용하는 construct 방법은 두번째 방법이다. 이 경우 어떤 data type을 처리할지 명확해 지기 때문에

자료 타입을 잘못 사용해서 발생하는 에러를 미리 방지할 수 있다.

마지막 방법은 일반 array 구조와 같이 initialize 단계에서 몇개의 element를 받을지 예상하는 방법이다. 

하지만 이 경우에도 size가 5를 넘더라도 ArrayList는 dynamic하게 메모리를 늘려 에러가 발생하지 않는다.

그렇기 때문에 어느정도 메모리를 사용할지 예상이 되는 경우 마지막 방식을 사용함으로 메모리 활용을 효율적으로

할 수 있다. 
