**결론: AsyncStorage에 저장할 데이터를 문자열로 바꾸지 않아서**

![](https://media.vlpt.us/images/3dots3craters/post/7044139b-db82-4655-8136-9a5d4e71561c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-12-14%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%209.38.02.png)

결정 버튼을 눌렀더니 앱이 에러메시지도 없이 강제 종료된다.

![](https://user-images.githubusercontent.com/66169740/146114116-f7625ff2-90a4-4bbc-9f9c-6abcd350d893.png)

앱이 강제 종료 전 마지막으로 도달한 함수는 위의 함수이다.

`await AsyncStorage.setItem(keyName, data);`
를 주석 처리했을 때는 앱이 꺼지지 않고 잘 작동하는 걸 보니 문제는 이 라인에 있는 듯 하다.
keyName은 문자열 @2021.12.14 인데 AsyncStorage에서 원하는 키의 이름 형식에 맞지 않아서 그런 것 아닐까? 하는 생각이 들었다.

![](https://media.vlpt.us/images/3dots3craters/post/4f1431e8-c3da-41ab-a2c0-6304149902fd/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-12-14%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%209.51.16.png)

아니었다. 공식문서 예시를 보니 키의 이름 형식이 문제가 아니라 그 이름으로 저장하려는 data에 문제가 있다는 걸 깨달을 수 있었다.

`setDataToStorage`는

`const absenceFunc = (ele) => setDataToStorage(ele, [foodName]);`
위의 함수에서 호출되고 있는데, 이때 data 자리에 길이가 1인 배열이 들어가고 있다. 그리고 이 배열을 그대로 스토리지에 저장하는 게 아니라 문자열로 바꿔서 저장해야 했다.

따라서 코드를 아래와 같이 바꿔보니

![](https://user-images.githubusercontent.com/66169740/146114267-ef332653-b671-4864-afbf-67831a8d0908.png)

앱이 꺼지지 않고 잘 실행되는 것을 확인할 수 있었다.

참고자료: https://react-native-async-storage.github.io/async-storage/docs/usage