# 이메일 신청서 연동

현재 신청서는 `Formspree`를 통해 Gmail로 접수되도록 연결되어 있습니다.

```js
const formEndpoint = "https://formspree.io/f/xwvzeeen";
```

신청서가 제출되면 Formspree에 등록한 Gmail 주소로 메일이 발송되고, 제출자는 이후 카카오톡 오픈채팅방으로 이동합니다.
