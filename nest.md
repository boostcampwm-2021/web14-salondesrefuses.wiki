## 기본 개념

- NestJS는 NodeJS 서버 측의 효율적이고, 확장 가능한 애플리케이션을 구축하기 위한 프레임 워크
- 내부적으로 강력한 HTTP 서버 프레임 워크인 Express 기반으로 되어 있다!

## NestJS 시작하기

```jsx
$ npm i @nestjs/cli
$ nest new <project-name>
```

- 위 명령어를 입력하면, NestJS를 사용하기 위한 여러 설정 파일들을 생성해준다.
- `eslinttc.js`
    - 코드를 깔끔하게 짤 수 있도록 도와주는 라이브러리
    - 타입스크립트 가이드 라인 제시
    - 주로 문법적인 오류
- `prettierrc`
    - 코드 fomatter
    - 작은 따옴표, 큰 따옴표, Indentation 등
- `nest-cli.json`
    - nest 프로젝트의 설정을 할 수 있는 파일
- `tsconfig.json`
    - 타입스크립트를 컴파일하는 방법을 설정
        - 어느 위치로 build할 것인지 등
- `tsconfig.build.json`
    - build 설정을 할 수 있는 파일
    

## HTTP Request Flow

- **Express**
    - Express로 개발 시 보통 아래와 같이 app.js → routes → controller의 흐름으로 HTTP 요청을 처리하였을 것이다.
    
    ```jsx
    // app.js
    app.use('/api/user', require('./routes/user'));
    app.use('/api/auth', require('./routes/auth'));
    ```
    
    ```jsx
    // routes/user.js
    router.get('/', userController.getUsers);
    router.get('/:id', userController.getUser);
    ```
    
    ```jsx
    // controllers/userController.js
    const getUsers = (req, res) => {
    		UserService
            .getUsers()
            .then(user => res.json(user))
            .catch(() => res.json(false)
    }
    ```
    
    - app.js가 진입점이 되고, 요청 URL에 따라 각각의 라우터 모듈로 분기된다.
    - 라우터는 해당 요청을 받아 컨트롤러에게 위임한다.
    - 컨트롤러는 해당 요청에 대한 로직을 수행한 뒤, 결과를 반환한다.
        - 이 과정에서 Layered architecture가 사용될 수 있다.
        - controller → service → repository

- **NestJS**
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d74d4dc7-16ba-4445-a114-ed882829ad1c/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211201T083009Z&X-Amz-Expires=86400&X-Amz-Signature=988ed70c546b0eedb12daae2e5ed21fe324529f9dd14a1f76538f732d489728d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    
    - NestJS에서도 비슷한 흐름으로 HTTP 요청을 처리하며, 여러가지 추상화된 미들웨어들을 제공한다.
    - 여기서는 추상화된 미들웨어들은 생략하고, controller 단의 로직만을 살펴보도록 하자.
    - main.ts → controller → service
    
    ```jsx
    // main.ts
    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module';
    
    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
      await app.listen(3000);
    }
    bootstrap();
    ```
    
    ```jsx
    // app.module.ts
    import { Module } from '@nestjs/common';
    import { AppController } from './app.controller';
    import { AppService } from './app.service';
    
    @Module({
      imports: [],
      controllers: [AppController],
      providers: [AppService],
    })
    export class AppModule {}
    ```
    
    ```jsx
    // app.controller.ts
    import { Controller, Get } from '@nestjs/common';
    import { AppService } from './app.service';
    
    @Controller()
    export class AppController {
      constructor(private readonly appService: AppService) {}
    
      @Get()
      getHello(): string {
        return this.appService.getHello();
      }
    }
    ```
    
    ```jsx
    // app.service.ts
    import { Injectable } from '@nestjs/common';
    
    @Injectable()
    export class AppService {
      getHello(): string {
        return 'Hello World!';
      }
    }
    ```
    
    - Nest에서는 main.ts가 진입점이 되는데, 이때 `await NestFactory.create(AppModule);` 의 `AppModule` 통해 요청 URL에 따라 로직을 처리할 `controller`, `service`, `repository`를 등록할 수 있다.
    - 이후, 요청 URL에 알맞은 컨트롤러가 해당 요청에 대한 로직을 수행한 뒤, 결과를 반환한다.
        - 이 과정에서 Layered architecture가 사용될 수 있다.
        - controller → service → repository
    

## Module이란 무엇인가

- `**@Module` 데코레이터로 정의된 클래스**
- 모듈들의 조합을 통해 NestJS의 구조가 결정된다.

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7e7513aa-e014-49eb-bd06-11b1f66c530a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211201T083421Z&X-Amz-Expires=86400&X-Amz-Signature=b31197b97b7b8bdde573bd028cfd2fd81d36fab101a66727c4f70fdc5e694d09&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

- 각 앱은 적어도 하나의 `root module` 이 존재하고, 이 모듈은 Nest가 `application graph` 를 만들어낼 시작 포인트를 잡아준다.
    - `application graph`는 Nest가 Module과 Provider 관계와 의존성을 결정할 때 사용하는 내부 데이터 구조이다.
- `@Module` 이 갖는 객체들은 아래와 같다.
    - **controllers**
        - 해당 모듈에서 정의된, 인스턴스화 되어야 하는 컨트롤러의 모음
        - 즉, 해당 모듈에서 사용되는 컨트롤러의 모음을 인스턴스화 해준다!
    - **providers**
        - Nest의 injector에 의해 인스턴스화 되고, 인스턴스들은 해당 모듈 안에서 최소한으로 공유된다.
        - 쉽게 말하면, 여기에 작성되어 있는 `@Injectable()` 데코레이터로 정의된 클래스를 인스턴스화 해준다!
    - **imports**
        - **import**된 모듈들의 리스트
        - 즉, 다른 모듈들을 **import**하여 연결해준다.
        - **import**한 다른 모듈에서 **exports** 로 설정한 provider가 있다면 사용할 수 있다.
    - **exports**
        - 해당 모듈에서 사용중인 provider 일부를 내보낼 수 있다.
        - 즉, **import**되는 모듈에서 사용할 provider를 지정할 수 있다.
- 그렇다면 여기서 다시 `main.ts` 코드를 살펴보도록 하자.
    
    ```jsx
    // main.ts
    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module';
    
    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
      await app.listen(3000);
    }
    bootstrap();
    ```
    
    - 위 코드에서 보이는 `AppModule`은 **root module** 이라고 할 수 있다.
    - Nest 애플리케이션 인스턴스를 만들기 위해서는 `NestFactory`라는 코어 클래스를 사용해야 한다.
        - `NestFactory.create()`를 사용하여 애플리케이션의 구조를 `AppModule`을 기반으로 하는 인스턴스를 생성한다는 것으로 이해할 수 있을 것 같다.

## Controller란 무엇인가

- **모든 MVC 패턴에서 Controller의 역할은 HTTP 요청을 받고, 응답을 해주는 역할을 한다.**

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b5bbfbbd-dfa2-4e6c-bfe5-af02feb4a52e/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211201T083435Z&X-Amz-Expires=86400&X-Amz-Signature=ae672d155be0a6efdfc6f12cf6213249e92f378116ba75128127ff4cbbdca5b1&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

- Controller는 코드를 보며 살펴보도록 하자.
    
    ```jsx
    import { Controller, Get } from '@nestjs/common';
    import { AppService } from './app.service';
    
    @Controller()
    export class AppController {
      constructor(private readonly appService: AppService) {}
    
      @Get()
      getHello(): string {
        return this.appService.getHello();
      }
    }
    ```
    
    - `@Controller` 데코레이터
        - 현재는 ()안이 비어있는데, 이는 `/` 경로에 대한 요청을 처리하는 Controller라는 것이다.
        - 만약 특정 경로에 대한 Controller로 변경하고 싶다면 () 안에 원하는 prefix를 설정할 수 있다.
            - 아래는 `/user` 경로에 대한 Controller 설정이다.
            
            ```jsx
            @Controller('user')
            ```
            
    - `@Get`, `@Post`, `@Put`, `@Delete` ...
        - `@Controller` 데코레이터의 선언은 해당 클래스가 Controller의 역할을 한다는 것이다.
        - 따라서 해당 클래스 안의 메서드들은 HTTP Method 형태대로 데코레이터를 선언할 수 있다.
            - 이를 활용하여 API를 Restful하게 작성할 수 있게 된다.
        - 이러한 데코레이터를 사용하여 작성한 메서드를 Handler라고 한다.
    - `@Res()`
        - Express처럼 response 객체를 직접 다루고 싶을 때 사용하는 데코레이터이다.
        - 아래 코드를 통해 쉽게 이해할 수 있을 것이다.
            
            ```jsx
            @Get()
            getHello(@Res() res): string {
              return res.status(200).send(this.appService.getHello());
            }
            ```
            
    - HTTP 요청을 처리하는 Controller 메서드에서 사용할 수 있는 데코레이터들
        - `@HttpStatus`
            - Http 상태 코드를 직접 지정하고 싶을 때 사용하는 데코레이터
            
            ```jsx
            @Post()
            @HttpCode(200)
            joinUser(@Body() user): string { ... }
            ```
            
        - `@Param()`
            - path variable을 추출할 때 사용하는 데코레이터
            
            ```jsx
            @Get(':userId')
            getUser(@Param('userId') id: string): string { ... }
            ```
            
            - 모든 path variable 가져오는 방법
            
            ```jsx
            @Get('/:id/:title')
            getBoard(@Param() params: string[]): void {
                console.log(params['id'], params['title']);
            }
            ```
            
        - `@Query()`
            - query string을 추출할 때 사용하는 데코레이터
            
            ```jsx
            @Get()
            getUser(@Query('userId') id: string): string { ... }
            ```
            
        - `@Body()`
            - HTTP 요청의 body를 추출할 때 사용하는 데코레이터
            
            ```jsx
            @Post()
            joinUser(@Body() user): string { ... }
            ```
            
            - 각각 가져오는 방법
            
            ```jsx
            @Post()
            createBoard(
            	@Body('title') title: string
            	@Body('description') description: string
            ): string { ... }
            ```
            
        

## Provider란 무엇인가

- **Provider는 Controller 외에 Service, Repository, Factory, Helper 등이 Provider로 취급된다.**
    - **Provider**의 Dependency를 등록하기 위해서는 `@Injectable()`이라는 데코레이터를 클래스에 선언해주어야 한다.
    - 그리고 `@Injectable()`로 선언된 Dependency는 Nest Runtime 시 Singleton 객체로 메모리상에 존재한다.
        - Default가 Singleton인 Scope는 직접 지정할 수도 있는데, 예를 들면 **REQUEST Scope**는 클라이언트의 요청이 있을 때마다 새로운 객체를 생성한다.
        - 아래는 각 Scope에 대한 설명이다.
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a260da56-89a5-4fb0-9a0e-8628d95f3a27/Untitled.png)
        
- **참고로 Provider를 사용하기 위해서는 Provider를 Nest에 등록해주어야 사용 가능하다.**
    - 등록하기 위해서는 사용하고자 하는 Provider를 `@Modules`의 `Providers`에 넣어주면 된다.
        - `@Modules`**의** `Providers`**는** **Provider의 Dependency를 Nest Core가 Register할 수 있도록 등록하는 곳이다.**
            - `@Injectable()` 데코레이터로 정의된 클래스를 인스턴스화 해주는 곳
- 이를 통해 객체 간에 서로 다양한 관계를 만들 수 있으며, 객체의 인스턴스를 연결하는 기능은 대부분 Nest 런타임 시스템에 위임될 수 있다.
    
    ```jsx
    // app.service.ts
    import { Injectable } from '@nestjs/common';
    
    @Injectable()
    export class AppService {
      getHello(): string {
        return 'Hello World!';
      }
    }
    ```
    
    <aside>
    💡 **여기서 중요한 점은 이러한 Dependency 들의 설계는 SOLID 원칙을 따르길 권장한다.**
    
    </aside>
    
    ### SOLID
    
    **1. 단일 책임 원칙 (SRP: Single Responsibility Principle)**
    
    객체는 단 하나의 책임 만을 가져야 하고 어떤 클래스를 변경해야 하는 이유는 오직 하나뿐 이어야 한다. 같은 이유로 변화하는 것끼리 묶고, 다른 이유로 변화하는 것끼리는 분리하라.
    
    **2. 개방-폐쇄 원칙 (OCP: Open-Closed Principle)**
    
    기존의 코드를 변경하지 않으면서(closed) 기능을 추가(Open)할 수 있어야 한다. 소프트웨어 엔티티가 확장에 대해 개방(Open)되어야 하지만, 변경에 대해서는 폐쇄(Closed)되어야 한다. 클래스 자체를 변경하지 않고도(Closed) 그 클래스를 둘러싼 환경을 바꿀 수 있어야 한다.
    
    **3. 리스코프 치환 원칙 (LSP: Liskov Substitution Principle)**
    
    부모 클래스와 자식 클래스 사이의 행위가 일관성이 있어야 한다. 부모 클래스의 인스턴스를 자식 클래스의 인스턴스로 대체해도 프로그램의 의미는 변화되지 않는다. 서브타입은 언제나 자신의 기반 타입(base type)으로 교체할 수 있어야 한다.
    
    **4. 인터페이스 분리 원칙 (ISP: Interface Segregation Principle)**
    
    인터페이스를 클라이언트에 특화되도록 분리시켜라. 클라이언트는 자신이 사용하지 않는 메소드에 의존 관계를 맺으면 안된다.
    
    **5. 의존 역전 원칙 (DIP: Dependency Inversion Principle)**
    
    의존 관계를 맺을 때, 변화하기 쉬운 것 또는 자주 변화하는 것보다는 변화하기 어려운 것, 거의 변화가 없는 것에 의존하라. 자주 변경하는 구체 클래스 대신 인터페이스나 추상 클래스에 의존하라.

### NestJS 미들웨어

- Pipes
    - 파이프는 요청 유효성 검사 및 페이로드 변환을 위해 사용된다.
- Filters
    - 필터는 오류 처리 미들웨어이다.
- Guards
    - 가드는 인증 미들웨어이다.
    - 지정된 경로로 통과할 수 있는 사람과 허용되지 않은 사람을 서버에 알려준다.
- Interceptors
    - 인터셉터는 응답 매핑 및 캐시 관리와 함께 요청 로깅과 같은 전후 미들웨어이다.
    - 각 요청 전후에 이를 실행하는 것은 매우 유용하다.

### 의존성 주입

- 흔히 생성자 주입을 할 때 아래와 같이 작성할 것이다.
    
    ```jsx
    @Controller('/board')
    export class BoardController {
        boardService: BoardService;
    
        constructor(boardService: BoardService) {
            this.boardService = boardService;
        }
    }
    ```
    
- 하지만 타입스크립트의 접근 제한자를 사용하여 위 코드를 더 간결하게 작성할 수 있는 방법이 있다.
    - 아래와 같이 `private`이나 `public`접근 제한자를 생성자 파라미터에서 사용하면 접근 제한자가 사용된 해당 파라미터가 암묵적으로 Class의 프로퍼티로 선언된다.
    
    ```jsx
    @Controller('/board')
    export class BoardController {
    
        constructor(private boardService: BoardService) {}
    }
    ```
    

### 모델의 타입 체크와 enum

- 타입 체크
    - Interface → 변수의 타입만 체크
    - Class → 변수의 타입 체크 + 인스턴스 생성 가능
- enum
    - 타입스크립트에서는 enum을 사용하여 값을 설정할 수 있다.
        - 자바를 생각하면 편해진다!
- Interface를 이용한 타입 checking
    
    ```jsx
    export interface Board {
    	id: number;
    	title: string;
    	description: string;
    	status: BoardStatus;
    }
    
    export enum BoardStatus {
    	PUBLIC = 'PUBLIC',
    	PRIVATE = 'PRIVATE'
    }
    ```
    
    ```jsx
    import { Injectable } from '@nestjs/common';
    
    @Injectable()
    export class BoardService {
    	private boards: Board[] = [];
    
        getBoards(): Board[] {
            return this.boards;
        }
    }
    ```
    

### DTO를 사용하여 데이터 유효성을 효율적으로 체크해보자!

- 요청 파라미터가 많은 상황에서 갑자기 프로퍼티 하나의 이름을 변경해야 한다고 생각하면 해당 프로퍼티를 사용하는 모든 곳을 변경해주어야 한다.
- 이 과정에서 실수 혹은 오류가 발생할 수 있고, 유지보수가 어려워진다.
- 이를 해결하기 위해 DTO를 사용하자.
- DTO 적용 전 코드
    
    ```jsx
    @Post()
    createBoard(
        @Body('title') title: string,
        @Body('description') description: string
    ): Board {
        return this.boardService.createBoard(title, description);
    }
    ```
    
- DTO 적용 후 코드
    
    ```jsx
    @Post()
    createBoard(@Body() boardDto: BoardDto): Board {
        return this.boardService.createBoard(boardDto);
    }
    ```
    

### NestJS의 Pipe란

- **파이프**는 **data transformation**과 **data validation**을 위해 사용되는 클래스이다.
    - **data transformation**이란 입력 데이터를 원하는 형식으로 변환하는 것이다.
        - 예를 들면 숫자로 받길 원하는데, 문자열 형식으로 온다면 파이프에서 자동으로 숫자로 바꿔준다.
    - **data validation**은 입력 데이터의 유효성 검사이다.
        - 예를 들면 아이디의 길이가 20자 미만인데, 20자 이상이 되면 에러를 발생시킨다.
- Nest는 메소드가 호출되기 직전에 **파이프**를 삽입하고, 파이프는 메소드로 향하는 인수를 수신하고, 이에 대해 동작한다.
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e8fddd88-131a-4247-8a49-330087a6b87b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211201T083511Z&X-Amz-Expires=86400&X-Amz-Signature=66891ec586d277229ccdb3666cf0cd36bb979aaaf7cfb28b40739132bb48adeb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
    
    - 파이프의 유효성 검사를 통과하면 메소드로 가게 되고, 통과하지 못하면 에러가 발생하게 된다.

### Pipe의 종류와 사용법

- **Handler-level Pipes**
    - **Handler 레벨**에서 @UsePipes() 데코레이터를 이용하여 사용할 수 있다.
    - 즉, 특정 Handler에만 작동하는 것이다.
    - 이 파이프는 모든 파라미터에 적용된다.
    
    ```tsx
    @Post()
    @UsePipes(pipe)
    createBoard(
    	@Body('title') title: string,
    	@Body('description') description: string
    ) {
    	...
    }
    ```
    
- **Parameter-level Pipes**
    - **Handler-level Pipes**보다 좀 더 좁은 개념의 파이프이다.
    - 특정 파라미터에게만 적용되는 파이프이다.
    
    ```tsx
    @Post()
    createBoard(
    	@Body('title', ParameterPipe) title: string,
    	@Body('description') description: string
    ) {
    	...
    }
    ```
    
- **Global-level pipes**
    - 애플리케이션 레벨의 파이프이다.
    - 클라이언트에서 들어오는 모든 요청에 적용된다.
    - 가장 상단 영역인 main.ts에 넣어주면 된다.
    
    ```tsx
    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
    	app.useGlobalPipes(GlobalPipes);
      await app.listen(3000);
    }
    bootstrap();
    ```
    
- **Built-in Pipes**
    - Nest JS에서 기본적으로 사용할 수 있게 만들어 놓은 6가지 파이프가 있다.
        - ValidationPipe
        - ParseIntPipe
            - 이 파이프는 숫자가 아닌 파라미터를 보낼 경우, `400 Bad Request` 에러를 뿜는다.
            - 반면 숫자인 경우, 문자열 형식을 숫자 형식으로 바꾸어준다.
            - 아래는 사용 예제이다.
            
            ```tsx
            @Get('/:id')
            getUserById(@Param('id', ParseIntPipe) id: number) {
            	...
            }
            ```
            
        - ParseBoolPipe
        - ParseArrayPipe
        - ParseUUIDPipe
        - DefaultValuePipe

### Pipe 설정해보기

- 아래 링크에서 유효성 검사를 위해 사용할 수 있는 여러가지 데코레이터들을 확인할 수 있다.
    - [https://github.com/typestack/class-validator#manual-validation](https://github.com/typestack/class-validator#manual-validation)
    - 예제로 값이 empty 빈 문자열, null, undefined가 아닌지 체크하는 데코레이터를 사용해보자.
        - pipe는 build-in으로 제공되는 유효성 검사 파이프(ValidationPipe)를 사용한다.
        - 요청 파라미터에 유효형 검사를 위한 데코레이터를 설정한다.
        
        ```jsx
        // board.dto.ts
        import { IsNotEmpty } from "class-validator";
        
        export class BoardDto {
            @IsNotEmpty()
            title: string;
        
            @IsNotEmpty()
            description: string;
        }
        ```
        
        ```jsx
        // board.controller.ts
        @Post()
        @UsePipes(ValidationPipe)
        createBoard(@Body() boardDto: BoardDto): Board {
            return this.boardService.createBoard(boardDto);
        }
        ```
        
        - 위와 같이 설정하면 title이나 description에 빈 문자열이 들어오면 `400 Bad Request` 에러가 뜬다.
    - 추가로, 아이디와 비밀번호의 길이와 조합에 대한 유효성 검사를 진행해보자
        - pipe는 build-in으로 제공되는 유효성 검사 파이프(ValidationPipe)를 사용한다.
        - 요청 파라미터에 유효형 검사를 위한 데코레이터를 설정한다.
        
        ```jsx
        // auth-credential.dto.ts
        import {IsString, Matches, MaxLength, MinLength} from "class-validator";
        
        export class AuthCredentialDto {
            @IsString()
            @MinLength(4)
            @MaxLength(20)
            username: string;
        
            @IsString()
            @MinLength(4)
            @MaxLength(20)
            @Matches(/^[a-zA-Z0-9]*$/, {
                message: 'password is not valid'
            })
            password: string;
        }
        ```
        
        ```jsx
        @Post('/signup')
        @UsePipes(ValidationPipe)
        signUp(@Body() authCredentialDto: AuthCredentialDto): Promise<User> {
            return this.authService.signUp(authCredentialDto);
        }
        ```
        
        - 위와 같이 설정하면 아이디와 비밀번호의 길이가 4 ~ 20 사이가 아닐 경우, `400 Bad Request` 에러가 뜬다.
        - 또한 비밀번호가 영어와 숫자의 조합이 아닐 경우, `400 Bad Request` 에러와 `@Matches(/^[a-zA-Z0-9]*$/, { message: 'password is not valid' })` 에서 설정한 메세지를 출력해준다.

### 예외 발생시키기

- 요청 데이터에 맞는 결과가 없을 경우
    - Nest에서 제공하는 예외를 발생시켜보자!
    
    ```jsx
    import {Injectable, NotFoundException} from '@nestjs/common';
    
    getBoardById(id: string): Board {
    const board = this.boards.find(boards => boards.id === id);
    
    if(!board) {
        throw new NotFoundException(`Cant find board with id ${id}`);
    }
    
    return board;
    }
    ```
    

### 커스텀 파이프 구현하기

- 모든 파이프는 `PipeTransform` 인터페이스를 구현해야 한다.
- 모든 파이프는 `PipeTransform` 인터페이스의 transform() 메소드를 구현해야 한다.
    - 이 메소드는 NestJS가 인자를 처리하기 위해 사용된다.
    - 메소드의 인자들 중 `value`는  전달된 값이고, `metadata`는 인자에 대한 메타 데이터를 포함한 객체이다.
    
    ```jsx
    // board.pipe.ts
    import {ArgumentMetadata, BadRequestException, PipeTransform} from "@nestjs/common";
    import {BoardStatus} from "../board.model";
    
    export class BoardPipe implements PipeTransform {
    
        readonly StatusOptions = [
            BoardStatus.PUBLIC,
            BoardStatus.PRIVATE
        ];
    
        transform(value: any, metadata: ArgumentMetadata): any {
            value = value.toUpperCase();
    
            if(!this.StatusOptions.includes(value)) {
                throw new BadRequestException(`${value} isn't in the status`);
            }
    
            return value;
        }
    }
    ```
    
    ```jsx
    // board.controller.ts
    @Patch('/:id')
    updateBoardStatus(
        @Param('id') id: string,
        @Body('status', BoardPipe) status: BoardStatus
    ): Board {
        return this.boardService.updateBoardStatus(id, status);
    }
    ```
    
    - 위의 커스텀 파이프는 인자로 넘어온 값이 `BoardStatus.PUBLIC`, `BoardStatus.PRIVATE` 이 아닌 경우, 예외를 발생시키는 파이프이다.

### JWT 토큰 발급해보기

- JWT를 NestJS와 결합해서 사용해보자.
    
    ```jsx
    $ npm i @nestjs/jwt @nestjs/passport passport passport-jwt
    ```
    
    - `@nestjs/jwt`
        - nestjs에서 jwt를 사용하기 위해 필요한 모듈
    - `@nestjs/passport`
        - nestjs에서 passport를 사용하기 위해 필요한 모듈
    - `passport`
        - passport 모듈
    - `passport-jwt`
        - jwt모듈
- 애플리케이션에서 JWT와 Passport를 사용할 수 있도록 각 모듈을 등록해주자!
    
    ```jsx
    @Module({
        imports: [
            TypeOrmModule.forFeature([UserRepository]),
            JwtModule.register({
                secret: process.env.JWT_SECRET_KEY,
                signOptions: {
                    expiresIn: 60 * 60,
                }
            }),
            PassportModule.register({ defaultStrategy: 'jwt' }),
        ],
        controllers: [ AuthController ],
        providers: [ AuthService ],
    })
    export class AuthModule {}
    ```
    
    - 위에서 `secret`은 JWT 비밀키 값이고, `expiresIn`은 토큰의 유효 시간을 지정하는 부분이다.
- 로그인 성공 시 JWT 토큰 발급해주기
    - 로그인 성공 여부는 AuthService에서 알 수 있는데, 성공했을 때 JWT를 생성해서 발급해주기 위해 아래와 같이 작성해보자!
    
    ```jsx
    @Injectable()
    export class AuthService {
        constructor(
            @InjectRepository(UserRepository)
            private userRepository: UserRepository,
            private jwtService: JwtService
        ) {}
    
        async signIn(authCredentialDto: AuthCredentialDto): Promise<{ accessToken: string }> {
            const { username, password } = authCredentialDto;
            const user = await this.userRepository.findOne({ username, password });
    
            if(!user) {
                throw new UnauthorizedException('login failed');
            }
    
            // JWT 발급
            const payload = { username };
            const accessToken = await this.jwtService.sign(payload);
    
            return { accessToken };
        }
    
    }
    ```
    
    - 앞서 `AuthModule`에다가 JWT를 사용하기 위해 JWT모듈을 등록해주었다.
    - 그러면 `AuthService`에서 JWT 토큰을 발급해주는 JwtService라는 객체를 의존성 주입 받아 사용할 수 있다.
        - 그냥 추상화가 너무너무 잘 되어있다..

## Reference

[[NestJS] Controller 개념 및 실습](https://medium.com/crocusenergy/nestjs-controller-%EA%B0%9C%EB%85%90-%EB%B0%8F-%EC%8B%A4%EC%8A%B5-9b69400d12a4)

[[NestJS] Providers 개념 및 실습](https://medium.com/crocusenergy/nestjs-providers-%EA%B0%9C%EB%85%90-%EB%B0%8F-%EC%8B%A4%EC%8A%B5-e811bccb809a)

[Documentation | NestJS - A progressive Node.js framework](https://docs.nestjs.com/fundamentals/injection-scopes)

[NestJS 빠르게 배우기 03](https://changhoi.github.io/posts/backend/nestjs-quicklearn-03/)

[https://www.youtube.com/watch?v=3JminDpCJNE](https://www.youtube.com/watch?v=3JminDpCJNE)

[GitHub - typestack/class-validator: Decorator-based property validation for classes.](https://github.com/typestack/class-validator#manual-validation)