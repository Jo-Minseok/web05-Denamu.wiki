## Mock API 구현

먼저 무한 스크롤 테스트를 위한 Mock API를 구현했다. 실제 서버 없이도 무한 스크롤을 테스트할 수 있도록 더미 데이터를 생성하고, 페이지네이션을 구현했다.

```tsx
const PAGE_SIZE = 12;

const generateMockPost = (id: number): Post => ({
  id: id.toString(),
  title: `블로그 포스트 #${id}`,
  author: `작성자 ${(id % 5) + 1}`,
  thumbnailUrl: `https://picsum.photos/640/480?random=${id}`,
  createdAt: new Date(Date.now() - id * 86400000).toISOString(),
});

const TOTAL_POSTS = Array.from({ length: 100 }, (_, i) => generateMockPost(i + 1));
```

`generateMockPost`는 ID를 기반으로 mock 게시물 데이터를 생성한다. 게시물의 작성자는 1부터 5까지 순환하도록 설계했고, 생성 날짜는 현재 시간으로부터 ID값에 따라 하루씩 차감되도록 구현했다. 총 100개의 게시물을 미리 생성해 `TOTAL_POSTS` 배열에 저장한다.

```tsx
interface FetchPostsResponse {
  posts: Post[];
  hasMore: boolean;
  nextPage: number | null;
}

export const fetchPosts = async (page: number = 1): Promise<FetchPostsResponse> => {
  await new Promise(resolve => setTimeout(resolve, 800));
  
  const start = (page - 1) * PAGE_SIZE;
  const end = start + PAGE_SIZE;
  const posts = TOTAL_POSTS.slice(start, end);
  const hasMore = end < TOTAL_POSTS.length;

  return {
    posts,
    hasMore,
    nextPage: hasMore ? page + 1 : null,
  };
};
```

`fetchPosts` 함수는 실제 API의 동작을 시뮬레이션한다. 800ms의 인위적인 지연을 추가해 실제 네트워크 요청과 유사하도록 구현했다. 

페이지 번호를 기반으로 해당 페이지의 게시물을 계산한다. 시작 인덱스는 `(페이지 번호 - 1) * PAGE_SIZE`로 계산된다. 예를 들어 2페이지를 요청하면 인덱스 12부터 23까지의 게시물을 반환한다. 

응답에는 게시물 배열뿐만 아니라 추가 데이터 존재 여부(`hasMore`)와 다음 페이지 번호(`nextPage`)도 포함되어 있어, 무한 스크롤의 종료 시점을 처리할 수 있다.

## useInfiniteScroll 커스텀 훅

무한 스크롤 로직을 재사용 가능한 형태로 분리하기 위해 데이터 fetching과 스크롤 감지 로직을 추상화해 만들었다.

### 인터페이스

```tsx
interface UseInfiniteScrollOptions<T> {
  fetchData: (page: number) => Promise<{
    data: T[];
    hasMore: boolean;
  }>;
  initialPage?: number;
}
```

UseInfiniteScrollOptions 인터페이스는 무한 스크롤 훅의 동작을 정의하는 설정을 담는다. 제네릭 타입 T를 사용해 다양한 데이터 구조를 유연하게 처리할 수 있도록 했다. `fetchData`는 페이지 번호를 받아 Promise를 반환하는 함수로, 비동기적으로 데이터를 가져오는 역할을 한다. 반환되는 Promise는 데이터 배열(`data`)과 추가 데이터 존재 여부(`hasMore`)를 포함한다. `initialPage`는 선택적 매개변수로 페이지네이션의 시작점을 지정할 수 있다. 지정하지 않으면 기본값 1이 사용된다.

예를 들어, 게시물 목록을 가져올 때는 T를 Post 타입(`useInfiniteScroll<Post>`)으로, 사용자 목록을 가져올 때는 User 타입(`useInfiniteScroll<User>`)으로 지정할 수 있다.

훅 내부에서는 네 가지 주요 상태들이 무한 스크롤의 동작을 제어한다.

```tsx
const [items, setItems] = useState<T[]>([]);
const [loading, setLoading] = useState(false);
const [hasMore, setHasMore] = useState(true);
const [currentPage, setCurrentPage] = useState(initialPage);
```

하나씩 살펴보자.

### items

```tsx
const [items, setItems] = useState<T[]>([]);

const loadMore = ( ... ) => {
	// ...
	try {
		// ...
		setItems(prev => [...prev, ...response.data]);
	} // ...
}
```

items는 제네릭 타입 T의 배열로 선언되어 다양한 데이터 타입을 지원한다. Post, User 등 여러 타입의 데이터도 처리할 수 있다. 새로운 데이터를 추가할 때는 스프레드 연산자(…)를 사용해 이전 상태(`prev`)를 펼치고 새로운 데이터(`response.data`)를 이어 붙이는 방식을 사용한다. 이렇게 함으로써 사용자가 스크롤할 때마다 새로운 데이터가 기존 배열에 누적되어 저장된다.

### loading

```tsx
const [loading, setLoading] = useState(false);

const loadMore = ( ... ) => {
	// ...
	setLoading(true);
	try {
		// data fetching
	} finally {
		setLoading(false); // 성공, 실패 관계 없이 로딩 상태 해제
	}
}
```

loading은 현재 데이터 fetching의 진행 상태를 추적한다. 초기 값은 false로 설정되고, 데이터 로딩 중에는 true, 완료시 false로 다시 전환된다. 

loading은 loadMore 함수 시작 부분의 가드 조건으로 사용되어 로딩 중 중복 요청을 방지한다. 또한 try-finally 구문을 통해 API 호출의 성공/실패 여부와 관계 없이 로딩 상태가 반드시 해제되도록 보장한다. 마지막으로 LoadingIndicator 컴포넌트의 조건부 렌더링으로 사용되어 사용자에게 현재 데이터를 불러오는 중임을 시각적으로 알려준다.

### hasMore

```tsx
const [hasMore, setHasMore] = useState(true);

const loadMore = ( ... ) => {
	if (loading || !hasMore) return;
	// ...
	
	try {
		// ...
		setHasMore(response.hasMore);
	} // ...
}
```

hasMore는 추가로 불러올 데이터의 존재 여부를 관리한다. 초기 값을 true로 설정함으로써 컴포넌트 마운트 시 첫 데이터 로딩이 반드시 실행되도록 보장한다. `loadMore` 함수 가드 조건에서 `!hasMore`를 체크해 더 이상 데이터가 없을 때 불필요한 API 호출을 방지한다. API 응답의 `hasMore` 값에 따라 업데이트하고, 만약 false인 경우 무한 스크롤의 종료 시점이 되어 더 이상 추가 데이터 로딩을 중단한다.

### currentPage

```tsx
const [currentPage, setCurrentPage] = useState(initialPage);

const loadMore = ( ... ) => {
	// ...
	
	try {
		// ...
		setCurrentPage(prev => prev + 1);
	} // ...
}
```

currentPage는 무한 스크롤의 페이지네이션을 관리한다. `initialPage`(기본값 1)부터 시작해, 데이터 로딩이 성공할 때마다 1씩 증가한다. 함수형 업데이트 패턴(`prev ⇒ prev + 1`)을 사용함으로써 이전 페이지 번호를 참조하고 증가시킨다. 이 상태는 `fetchData` 함수 호출 시 인자로 전달되어 백엔드에서 어떤 페이지의 데이터를 반환할지 결정하는 데 사용된다. 각 페이지는 고정된 수의 아이템을 포함해 일관된 데이터 청크 단위로 로딩이 이루어진다.

### observerTarget (ref)

```tsx
const observerTarget = useRef<HTMLDivElement>(null);

useEffect(() => {
  const observer = new IntersectionObserver(
    entries => {
      if (entries[0].isIntersecting && !loading && hasMore) {
        loadMore();
      }
    },
    { threshold: 0.1 }
  );

  if (observerTarget.current) {
    observer.observe(observerTarget.current);
  }

  return () => observer.disconnect();
}, [loadMore]);
```

Intersection Observer API는 특정 요소가 뷰포트(화면)에 들어오는 것을 감지하는 브라우저 API다. 무한 스크롤에서는 이를 활용해 추가 데이터 로딩의 타이밍을 제어한다.

```tsx
const observerTarget = useRef<HTMLDivElement>(null);
```

observerTarget이라는 ref를 생성해 스크롤 감지를 위한 DOM 요소를 참조한다. 이 ref는 컨텐츠 목록의 가장 하단에 위치한 요소에 연결되며, 해당 요소가 화면에 보일 때 추가 데이터 로딩을 트리거하는 역할을 한다. 

useRef 훅의 제네릭 타입을 HTMLDivElement로 지정해 div 요소에 대한 타입 안정성을 확보하고, null로 초기화함으로써 ref가 아직 어떤 DOM 요소에도 연결되지 않은 초기 상태임을 명시한다. 

ref는 React의 렌더링 사이클과 독립적으로 값을 유지하므로, 컴포넌트가 리렌더링되어도 ref가 참조하는 DOM 요소는 계속 유지된다.

```tsx
const observer = new IntersectionObserver(callback, options);
```

useEffect 내에서 IntersectionObserver 인스턴스를 생성하는데, 이 때 두 가지 중요한 매개변수를 전달한다. 첫 번째는 콜백 함수로, 관찰 대상 요소의 가시성이 변경될 때마다 실행된다. 

두 번째는 옵션 객체로 threshold 값을 0.1로 설정해 요소가 10% 이상 보일 때 콜백이 실행되도록 한다. threshold가 1에 가까울수록 요소가 더 많이 보여야 콜백이 실행된다.

```tsx
entries => {
  if (entries[0].isIntersecting && !loading && hasMore) {
    loadMore();
  }
}
```

콜백 함수는 세 가지 조건을 확인한다. 먼저 `entries[0].isIntersecting`을 통해 관찰 대상 요소가 실제로 화면에 보이는지 확인한다. entries 배열의 첫 번째 요소로 사용하는 이유는 하나의 요소만 관찰하기 때문이다.

그 다음 `!loading` 조건으로 현재 데이터를 가져오는 중이 아닌지 확인해 중복 요청을 방지한다. 

마지막으로 `hasMore` 조건으로 더 불러올 데이터가 있는지 확인한다. 이 세 가지 조건이 모두 충족되면 `loadMore` 함수를 호출해 다음 페이지의 데이터를 불러온다.

```tsx
// 관찰 시작
if (observerTarget.current) {
  observer.observe(observerTarget.current);
}

// 관찰 종료 및 정리
return () => observer.disconnect();
```

`observer.observe()`를 통해 실제 DOM 요소에 대한 관찰을 시작한다. `current`가 존재하는지 확인하는 조건문을 통해 관찰을 시작한다. 

컴포넌트가 언마운트 될 때는 `observer.disconnect()`를 호출해 모든 관찰을 중단하고 메모리 누수를 방지한다. 이러한 정리 작업은 `useEffect`의 cleanup 함수로 반환되어 컴포넌트가 언마운트 될 때 자동으로 실행된다. 

## LoadingIndicator 구현

```tsx
import { Loader2 } from "lucide-react";

export const LoadingIndicator = () => {
  return (
    <div className="h-12 flex items-center justify-center gap-3 mt-4">
      <Loader2 className="h-5 w-5 animate-spin text-gray-500" />
      <p className="text-gray-500 text-sm font-medium">포스트를 불러오는 중...</p>
    </div>
  );
};
```

LoadingIndicator 컴포넌트를 통해 데이터 로딩 상태를 시각적으로 표시한다. lucide-react 라이브러리의 Loader2 아이콘으로 회전하는 스피너와 함께 로딩 메시지를 표시한다. 스피너에는 animate-spin 클래스를 적용해 회전할 수 있게 했고 전체적으로 회색 톤을 사용했다. 무한 스크롤에서 observerTarget div 내부에 조건부로 렌더링된다.

## 결과

[[무제.mov](https://prod-files-secure.s3.us-west-2.amazonaws.com/91f82ee0-2609-4f82-8f1b-0022e71d13fc/31dc366a-369e-4c80-a2e9-6c4b2aab96a5/%E1%84%86%E1%85%AE%E1%84%8C%E1%85%A6.mov)](https://prod-files-secure.s3.us-west-2.amazonaws.com/91f82ee0-2609-4f82-8f1b-0022e71d13fc/31dc366a-369e-4c80-a2e9-6c4b2aab96a5/%E1%84%86%E1%85%AE%E1%84%8C%E1%85%A6.mov)