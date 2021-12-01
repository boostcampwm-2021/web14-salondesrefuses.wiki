## Next.js 개요 및 기본 기능

React의 SSR을 쉽게 구현할 수 있게 도와주는 '프레임워크'

React도 SSR을 고려하여 설계되었기 때문에 자체적으로도 구현이 가능하지만, 복잡하기 때문에 Next.js를 사용한다.

[Routing: Dynamic Routes | Next.js](https://nextjs.org/docs/routing/dynamic-routes)

공식 문서가 꽤 괜찮다.

## 그냥 React와 Next.js+React의 차이

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/739b9a6d-4528-480d-8ab8-c2e1338e4925/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211201T083654Z&X-Amz-Expires=86400&X-Amz-Signature=34e1e5248d0196bcb488f26c336cb6b9af886a35f232e48a36d4dc82cff09e90&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

- 일반적인 React 렌더링
    - `render()` 함수 실행 → `ComponentDidMount()` 실행(데이터 가져옴) ⇒ 페이지 완성까지 총 2번 렌더링이 일어남.
- Next.js
    - `~~getInitialProps()~~`함수를 통해 먼저 데이터를 가져온 후 렌더링 ⇒ 페이지 완성까지 단 한번의 렌더링
        - Next.js 9버전 이상에서는 `~~getInitialProps~~` 대신
        - `getStaticProps()`, `getStaticPaths()`, `getServerSideProps()` 를 사용한다.
- SSR은 초기 로딩 속도는 빠르지만, 페이지 이동 시 CSR보다 느리다.
    - 중복되는 파일을 새로 받아야 한다.

## Next.js 핵심 기능

1. 코드 스플리팅
    
    필요에 따라 파일을 불러올 수 있도록 함 ⇒ 여러 파일을 분리하는 코드 스플리팅
    
    Single Page Application을 Multi Page Application으로 분리, 라우팅도 간편하다.
    
    - `pages` 폴더 안에 페이지 역할을 하는 컴포넌트를 생성만 하면 자동으로 라우팅이 됨.
    - `_` (언더바)가 붙은 페이지 컴포넌트는 라우팅에서 제외된다.
2. 간단한 클라이언트 사이드 라우팅
3. `getStaticProps()`
    
    페이지마다 사전에 불러와야 할 데이터가 있을 때 사용
    
    > Fetch data at build time, pre-render for Static Generation
    > 
    
    빌드 시 고정되는 값, 빌드 이후 변경이 불가능하다.
    
    ```jsx
    const Blog({ posts }) {
    	return (
    		<ul>
    			{posts.map(post => <li>{post.title}</li>)}
    		</ul>
    	}
    }
    
    export async function getStaticProps() {
    	const res = await fetch("https://.../posts");
    	const posts = await res.json();
    
    	return {
    		props : { posts }
    	};
    }
    
    export default Blog;
    ```
    
    `Blog` 컴포넌트가 불리면 자동으로 먼저 `getStaticProps()` 함수를 호출 → props를 설정한 후 컴포넌트를 렌더링
    
4. `getStaticPaths()`
    
    > if a page has dynamic routes and uses `getStaticProps`
    > 
    > 
    > ![스크린샷 2021-10-25 오후 7.46.52.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9b19e7aa-d930-48db-9ce2-bf56b3e2d40f/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-10-25_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7.46.52.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211201T083719Z&X-Amz-Expires=86400&X-Amz-Signature=687444d9fb6eed24c072697e4ef90d5469e20d01e00caaca46d8f494cc4ca68e&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202021-10-25%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE%25207.46.52.png%22&x-id=GetObject)
    > 
    - 빌드타임때 정적으로 렌더링할 경로 설정
    - 이곳에 정의하지 않은 하위 경로는 접근해도 페이지가 안뜬다.
        - 동적 라우팅 : 라우팅되는 경우의 수를 따져서 하위로 넣음
    - TypeScript
        
        ```jsx
        import { GetStaticPaths } from 'next'
        
        export const getStaticPaths: GetStaticPaths = async () => { ... }
        ```
        
    
    ```jsx
    export async function getStaticPaths() {
    	return {
    		paths: [
    			{ params : { id: 1 } },
    			{ params : { id: 2 } },
    		],
    		fallback: true,
    	};
    }
    ```
    
    - `path` : required
        - 어떤 경로를 미리 렌더링할지 정한다.
        - `pages/posts/[id].js` 파일이 있고 이걸 이용해 동적인 라우팅을 하려는 경우
        - 이 페이지에서 `getStaticPaths` 함수를 정의해 export 해야 한다.
        - Next.js는 `pages/posts/[id].js` 를 이용해 정적으로 `posts/1`, `posts/1` 를 빌드타임에 생성한다.
    - `fallback` : required
        - boolean
        - false : `paths` 를 통해 리턴되지 않은 경로는 404 페이지를 띄운다.
            - pre-render 해둘 페이지가 적을 경우 사용한다.
        
        ```jsx
        // pages/posts/[id].js
        
        function Post({ post }) {
          // 컴포넌트 : Post를 렌더링
        }
        
        // 빌드타임에 호출되는 함수
        export async function getStaticPaths() {
          const res = await fetch('https://.../posts')
          const posts = await res.json()
        
          const paths = posts.map((post) => ({
            params: { id: post.id },
          }))
        
          return { paths, fallback: false } // 다른 경로 허용하지 않음.
        }
        
        // 빌드타임에 호출되는 함수 2
        export async function getStaticProps({ params }) {
        	// getStaticPaths에서 정의한 정적 페이지들의 렌더링 전 props를 정의
          const res = await fetch(`https://.../posts/${params.id}`)
          const post = await res.json()
        
          return { props: { post } }
        }
        
        export default Post
        ```
        
    - true : `paths` 에 정의해둔 페이지들은 빌드타임에 정적으로 만들어둔다.
        - `paths` 에 정의해두지 않은 페이지라도 404를 띄우지 않는다.
        - "fallback" version of the page를 렌더링 ⇒ 정적 페이지가 아니라 SSR이 아님.
        - 백그라운드에서 `getStaticProps` 를 통한 정적 props 생성은 한다.
            - props(JSON) 생성이 끝나면 fallback 페이지에서 본래 페이지로 swap된다.
        - 매우 많은 정적 페이지를 렌더링해야 하는 경우 유용하다. ex. 게시판 등
5. Fallback Pages
    - 페이지의 props 부분이 비어있게 된다.
    - `router` 를 이용해 fallback페이지인지 아닌지 알 수 있다.
        - `router.isFallback` 이 `true`
    
    ```jsx
    // pages/posts/[id].js
    import { useRouter } from 'next/router'
    
    function Post({ post }) {
      const router = useRouter()
    
    	// data fetching 등으로 인해 페이지가 아직 생성되지 않은 경우
    	// getStaticProps()가 끝날때까지 아래 jsx를 렌더링
      if (router.isFallback) {
        return <div>Loading...</div>
      }
    
      // 진짜 렌더링 부분
    	return ...
    }
    
    // 빌드 타임에 호출
    export async function getStaticPaths() {
      return {
        // Only `/posts/1` and `/posts/2` are generated at build time
        paths: [{ params: { id: '1' } }, { params: { id: '2' } }],
        // Enable statically generating additional pages
        // For example: `/posts/3`
        fallback: true,
      }
    }
    
    // 빌드 타임에 호출 2
    export async function getStaticProps({ params }) {
      // params는 id를 포함하는 객체임
      const res = await fetch(`https://.../posts/${params.id}`)
      const post = await res.json()
    
      return {
        props: { post },
        revalidate: 1,
      }
    }
    
    export default Post
    ```
    
6. `getServerSideProps()`
    - 이 함수를 async 키워드와 함께 export 하면 Next.js는 `getServerSideProps` 가 리턴하는 데이터를 사용해 각 request마다 pre-render.
    
    ```jsx
    export async function getServerSideProps(context) {
    	return {
    		props: {},
    	}
    }
    ```
    
    - `context` 는 아래와 같은 키를 갖는다.
        - `params` : 페이지가 동적 라우팅을 사용하는 경우 라우팅 파라미터를 담고 있는 객체.
        - `req` , `res`
        - `query` : 쿼리스트링을 담고 있는 객체
        - `preview` : 페이지를 preview mode로 사용할지 말지 결정. boolean
        - `previewData` : setPreviewData에 의해 설정된 데이터
        - `resolvedUrl` , `locale`, `locales`, `defaultLocale`
    - 리턴하는 객체
        - `props` : optional, object
            - 페이지 컴포넌트가 받을 props 객체
            - serializable object이거나 serializable object를 resolve하는 Promise여야 한다.
        - `notFound` : optional, boolean
            - 404 페이지를 보여줄지 말지.
            

## Image Optimization

- `Image` 태그 기본 제공 : `import Image from 'next/image'`
    - src 속성을 통해 이미지를 지정할 수 있음.
- static한 경로를 통해 이미지를 import한 후 src에 지정하면 된다.
- src : URLString이거나 정적 이미지를 import해온 값이어야 함.

## 라우팅

- file-system based router → `pages`  디렉토리 안에 있는 파일을 알아서 라우팅한다.
- Index routes
    - `pages/index.js` → `/`
    - `pages/blog/index.js` → `/blog`
- Nested routes
    - `pages/blog/first-post.js` → `/blog/first-post`
- Dynamic route segments
    - `pages/blog/[slug].js` → `/blog/:slug` (`/blog/hello-world`)
    - `/pages/[username]/settings.js` → `/:username/settings` (`/foo/settings` )
    - `pages/post/[...all].js` → `/post/*` (`/post/2020/id/title`)
- Linking between pages
    - `Link` 태그가 제공된다 (`import Link from 'next/link'` )
    - 상대경로로 적어주면 된다.
- Linking to dynamic paths
    
    ```jsx
    import Link from 'next/link'
    
    function Posts({ posts }) {
      return (
        <ul>
          {posts.map((post) => (
            <li key={post.id}>
              <Link href={`/blog/${encodeURIComponent(post.slug)}`}>
                <a>{post.title}</a>
              </Link>
            </li>
          ))}
        </ul>
      )
    }
    
    export default Posts
    ```
    
- Injecting the router
    - React 컴포넌트에서 `router` 객체에 접근하기 위해서는
    - `useRouter`(훅)이나 `withRouter`(HOC)를 사용한다.

## [https://www.youtube.com/watch?v=pdWQvfQBSGg](https://www.youtube.com/watch?v=pdWQvfQBSGg)

여기 굉장히 좋아여👍👍👍👍