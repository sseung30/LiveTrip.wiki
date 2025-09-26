
### 용도 
- next 데이터 캐시가 필요하지 않은 개인화된 요청, 무한스크롤등에 적합할듯.
- 공용 페이지들은 fetch를 이용한 next 데이터 캐시를 이용하는게 적합

### react-query의 역할
- 상위 서버 컴포넌트에서 prefetch 하여 하위 클라이언트 컴포넌트에서 사용할 수 있도록 설정
	- 내부 클라이언트 컴포넌트들에서 캐시된 fetch 데이터를 공유할 수 있음
	- props로 일일이 내려주지 않아도 useQuery로 캐시에 접근할 수있음

이 과정에서 `dehydrate`, `hydrate`가 필요함.

`dehydrate`: 서버에서 react query의 상태를 클라이언트로 전송할 수 있는 형태로 만들기 위해 사용
서버에서 prefetch한 후, 데이터를 직렬화하여 클라이언트로 전송

`hydrate`: 클라이언트 측에서 직렬화된 상태를 받아 react-query의 상태로 변환하는 과정, 서버에서 prefetch한 데이터를 클라이언트의 쿼리 캐시에 적용하여, 별도의 요청없이 데이터를 사용할 수 있게함.

#### 참고자료
[Next.js app router에서 React Query 사용하면서 고민했던 것들](https://soobing.github.io/react/next-app-router-react-query/)
https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr#prefetching-and-dehydrating-data

### 상위 서버 컴포넌트에서 프리페칭하고 하위 클라이언트 컴포넌트에서 캐시된 react-query를 사용할 수 있게 하기.

1. 서버 사이드에서 prefetchQuery를 사용해서 데이터를 미리 가져와서 캐시에 저장한다.  
2. 클라이언트에서 사용할수있게 dehydrate 하여 HydrationBoundary 컴포넌트로 전달한다.  
```tsx
// app/posts/page.jsx
import {
  dehydrate,
  HydrationBoundary,
  QueryClient,
} from '@tanstack/react-query'
import Posts from './posts'

export default async function PostsPage() {
  const queryClient = new QueryClient()

  await queryClient.prefetchQuery({
    queryKey: ['posts'],
    queryFn: getPosts,
  })

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Posts />
    </HydrationBoundary>
  )
}
```
3. HydrationBoundary 컴포넌트는 클라이언트 컴포넌트가 실행 되기전에 react-query의 내부 캐시를 구성한다.(서버에서 prefetch 하여 react-query로 캐싱 한 쿼리들을 클라이언트에서 사용할 때도 유지)

4. 클라이언트 컴포넌트가 실행되면 useQuery를 호출하고 hydrate된 캐시를 확인하고 사용한다.

```tsx
// app/posts/posts.jsx
'use client'

export default function Posts() {
  const { data } = useQuery({
    queryKey: ['posts'],
    queryFn: () => getPosts(), // 캐싱 되어있음
  })
  
  ....
}
```


