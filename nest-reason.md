## 첫 번째 이유

- Express로 개발 시 개발자가 패턴을 컨트롤할 수 있기 때문에 협업에 있어서 통일성이 사라지고,
유지 보수가 힘들어질 수 있다.
- 이에 반해 NestJS는 모듈, 컨트롤러, 서비스 등 각 계층의 역할이 확실하기 때문에 통일성있는
개발을 할 수 있게 된다.

## 두 번째 이유

![image](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d74d4dc7-16ba-4445-a114-ed882829ad1c/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211201T083009Z&X-Amz-Expires=86400&X-Amz-Signature=988ed70c546b0eedb12daae2e5ed21fe324529f9dd14a1f76538f732d489728d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

- http request → response 에 대한 처리 파이프라인인 이미 Middleware -> Guards -> interceptors -> pips -> controller 단계별로 정의되어 있어서 middleware가 순서에 의해 꼬일 이유가 없다.