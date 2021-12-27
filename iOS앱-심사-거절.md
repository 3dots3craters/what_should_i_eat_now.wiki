### 해결 방법: app.json에서 ios 안에 infoPlist의 내용을 작성하면 된다.

거절 사유: 유저의 위치 사용 권한을 요청할 때 어떤 용도로 사용할 것인지를 고지하지 않아서😞

구체적인 거절의 메시지는 아래와 같다.
![](https://images.velog.io/images/3dots3craters/post/2245ec91-db7c-4c9c-ba98-68e3e95b8a3f/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-12-27%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%2012.59.22.png)

생각보다 해결방법을 친절하게 제시해주었기 때문에 그에 따르기만 하면 됐다. 앱의 info.plist라는 파일에 어떤 용도로 사용자의 정보가 사용될지에 관한 설명을 추가해주면 되는 것인데, 여기서 문제가 하나 있었다. 

나는 react native에서 expo를 이용해 작업을 진행했기 때문에 내 프로젝트에서는 info.plist라는 파일에 접근할 수 없었다. **존재하지 않는 파일에 어떻게 내용을 추가하지? **


답은 **expo 공식 문서**에 있었다.

![](https://images.velog.io/images/3dots3craters/post/c3263f14-b31f-4c54-9f8a-39443c55dd77/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-12-27%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%201.22.16.png)

위의 설명과 같이 **app.json**의 **ios** 항목에 어떤 용도로 사용자의 위치정보를 사용할 것인가를 적어 넣었다.

```
"ios": {
...
"infoPlist": {
        "NSLocationWhenInUseUsageDescription": "This app uses the location to find a restaurant that sells recommended food around the user."
      }
   ```


이때 사용자의 허용을 구하는 게 위치 사용 권한인지, 카메라접근 권한인지 등에 따라 작성해야 하는 **key**는 다르다. 
<code>참고자료2</code>의 문서를 보고 자신에게 필요한 **key**와 그 **값**을 작성하면 된다.

----

#### 참고자료
1. https://docs.expo.dev/distribution/app-stores/
2. https://github.com/expo/expo/blob/master/exponent-view-template/ios/exponent-view-template/Supporting/Info.plist#L28-L45



