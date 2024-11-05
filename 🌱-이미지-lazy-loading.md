# Lazy Loading 소개

Lazy Loading(지연 로딩)은 웹페이지의 초기 로드 시 모든 이미지를 한 번에 로드하지 않고, 사용자의 브라우저 뷰포트에 이미지가 들어올 때 해당 이미지를 로드하는 기술이다. `필요한 시점에 필요한 리소스를 로드한다`는 개념을 기반으로 수행한다.

## 왜 필요한가

모든 웹사이트에서 이미지는 필수적인 존재이기 때문에, Lazy Loading은 웹 성능 최적화 측면에서 중요한 요소가 될 수 있다. 웹 페이지 초기 로드 시 모든 이미지를 한꺼번에 다운로드 하면, 페이지 로딩 시간이 길어지고 불필요한 네트워크 대역폭을 사용한다. 특히 모바일 환경에서는 데이터 사용량과 직결되는 문제이기 때문에 더욱 조심해야 한다. 서버 측면에서도 동시 다운로드 요청이 감소해서 부하를 줄일 수 있다는 장점이 있다.

Lazy Loading을 구현하면 초기 페이지 로딩 속도가 개선되어 사용자가 콘텐츠를 더 빨리 볼 수 있다. 또한 스크롤할 때마다 필요한 이미지만 순차적으로 로드되므로, 자연스러운 사용자 경험을 제공할 수 있다. 여기에 스켈레톤 UI를 함께 구현하면 이미지 로딩 중에도 레이아웃이 깨지지 않고 안정적인 화면을 유지할 수 있다.

## 도입하면 좋은 예시

특히 이미지가 많은 갤러리, 그리드 레이아웃, 긴 스크롤이 필요한 페이지, 이미지 중심의 콘텐츠에서 Lazy Loading 효과가 더욱 두드러진다. 우리의 기술 블로그 모음 서비스는 다수의 블로그 포스트 썸네일을 그리드 형태로 보여주어야 하기 때문에, Lazy Loading 도입이 필수적이라고 판단하였다.

# 구현

## LazyImage 컴포넌트

LazyImage 컴포넌트는 Intersection Observer API를 활용하여 이미지의 지연 로딩을 구현한다. Intersection Observer는 브라우저의 뷰포트와 설정한 요소의 교차점을 관찰해 요소가 화면에 보이는지 여부를 확인할 수 있게 해준다. 먼저 컴포넌트의 기본 구조와 상태 관리를 살펴보자.

```tsx
export const LazyImage = ({ src, alt, className, wrapperClassName }: LazyImageProps) => {
  const [isLoaded, setIsLoaded] = useState(false);
  const [isInView, setIsInView] = useState(false);
  const imgRef = useRef<HTMLDivElement>(null);
  // ...
}
```

여기서 `isLoaded`는 이미지의 로드 완료 여부를, `isInView`는 이미지가 화면에 보이는지 여부를 관리한다. `imgRef`는 Intersection Observer가 관찰할 DOM 요소를 참조하기 위해 사용된다.

다음으로 Intersection Observer를 설정하고 관찰을 시작하는 부분이다.

```tsx
	// ...
	useEffect(() => {
	  const observer = new IntersectionObserver(
	    ([entry]) => {
	      if (entry.isIntersecting) {
	        setIsInView(true);
	        observer.disconnect();
	      }
	    },
	    { rootMargin: "50px" }
	  );
	
	  if (imgRef.current) {
	    observer.observe(imgRef.current);
	  }
	
	  return () => observer.disconnect();
	}, []);
	// ...
```

이미지가 화면에 보이기 시작하면, `isInView` 상태가 true로 변경되고, 이후 observer는 더 이상 관찰할 필요가 없으므로 연결을 해제한다. `rootMargin` 값을 설정해 실제 화면에 보이기 50px 전에 미리 로딩을 시작한다.

여기서 주목할 점은 각각의 LazyImage 컴포넌트가 자신만의 Observer를 생성한다는 것이다. 현재는 더미 데이터를 사용하고 있어 문제가 없지만, 실제 서비스에서 많은 수의 게시글을 한 번에 렌더링하면 그만큼의 Observer가 생성되어 성능 이슈가 발생할 수 있다. 추후 무한 스크롤 구현을 통해 한 번에 렌더링되는 컴포넌트의 수를 제한함으로써 해결할 예정이다.

마지막으로 컴포넌트의 렌더링 부분이다.

```tsx
	return (
	  <div ref={imgRef} className={cn("relative overflow-hidden", wrapperClassName)}>
	    {!isLoaded && <div className="absolute inset-0 bg-gray-300 animate-pulse rounded-lg" />}
	    {isInView && (
	      <img
	        src={src}
	        alt={alt}
	        className={cn(
	          "w-full h-full object-cover transition-opacity duration-300",
	          isLoaded ? "opacity-100" : "opacity-0",
	          className
	        )}
	        onLoad={() => setIsLoaded(true)}
	      />
	    )}
	  </div>
	);
```

렌더링은 크게 두 부분으로 나뉜다. 먼저 이미지가 로드되기 전까지는 스켈레톤 UI를 보여준다. 사용자에게 로딩 중임을 시각적으로 표현하고, 갑작스러운 레이아웃 변화를 방지한다. 

다음으로 컴포넌트가 뷰포트에 들어왔을 때(`isInView`가 true일 때) 실제 이미지를 렌더링한다. 이미지 로드가 완료되면 `opacity` 트랜지션을 통해 부드럽게 나타나도록 처리했다.

## 기존 PostCard 컴포넌트 활용

LazyImage 컴포넌트를 블로그 포스트 카드에 적용하는 방법을 살펴보자.

```tsx
export const PostCard = ({ post }: PostCardProps) => {
  return (
    <div className="flex flex-col rounded-lg border bg-white shadow-sm hover:shadow-md transition-shadow">
      <div className="aspect-[16/9] relative bg-gray-100 flex items-center justify-center">
        {post.thumbnailUrl ? (
          <LazyImage
            src={post.thumbnailUrl}
            alt={post.title}
            className="w-full h-full object-cover"
            wrapperClassName="w-full h-full"
          />
        ) : (
          <div className="text-gray-400">
            <ImageIcon className="w-8 h-8" />
          </div>
        )}
      </div>
      <div className="p-4">
        <h3 className="text-lg font-semibold text-gray-900 mb-2 line-clamp-2">{post.title}</h3>
        <div className="text-sm text-gray-500">{post.author}</div>
      </div>
    </div>
  );
};
```

PostCard 컴포넌트는 조건부 렌더링을 통해 썸네일 이미지 처리를 구현한다. `thumbnailUrl`이 존재하는 경우 LazyImage 컴포넌트를 사용해 이미지를 Lazy Loading하고, 없는 경우 기본 아이콘을 표시한다.

여기서 LazyImage에 전달하는 `className`과 `wrapperClassName` props를 통해 이미지와 래퍼 요소의 스타일을 각각 제어할 수 있다.

- `className`: 실제 `img` 태그에 적용되는 스타일
- `wrapperClassName`: 이미지를 감싸는 `div` 컨테이너에 적용되는 스타일

실제로 여러 개의 PostCard가 그리드 형태로 표시될 때, 각 카드의 이미지는 화면에 들어올 때마다 순차적으로 로드된다. 이는 스크롤 시 자연스러운 사용자 경험을 제공하면서도, 초기 페이지 로드 시간과 리소스 사용을 최적화할 수 있게 해준다.

## 결과 및 향후 계획

https://github.com/user-attachments/assets/f04662c8-241f-4d8c-b91d-af2c8ccfbc73


이렇게 구현된 Lazy Loading은 프로젝트를 최적화하는데 도움이 되었다. 사용자가 실제로 보는 영역의 이미지만 로드하기 때문에 초기 페이지 로드 시간이 단축되었고, 불필요한 네트워크 요청을 줄일 수 있었다. 또한 스켈레톤 UI와 페이드인 효과를 통해 자연스럽게 로딩되고 있다는 것을 사용자에게 보여줄 수 있었다.

앞으로 추가적으로 몇 가지 도전 사항들이 남아있다. 앞서 설명했듯이 각 LazyImage 컴포넌트마다 별도의 Observer가 생성되므로, 많은 수의 게시글을 동시에 렌더링할 경우 성능 이슈가 발생할 수 있다. 다음 단계에서 구현할 무한 스크롤 기능을 통해 개선할 예정이다. 무한 스크롤은 한 번에 렌더링되는 컴포넌트의 수를 제한함으로써 Observer의 수를 적절히 관리할 수 있게 해줄 것이다.

현재는 더미 데이터를 사용하고 있지만, 실제 서비스를 위해서는 서버 API 연동이 필수적이다. API 연동 시에는 페이지네이션과 함께 무한 스크롤을 구현해 한 번에 로드되는 데이터의 양을 제한할 계획이다. 앞서 언급한 Observer 수의 제한과 함께 전반적인 애플리케이션의 성능 향상에 도움이 될 것이다. 또한 실제 환경에서는 네트워크 문제나 잘못된 이미지 URL로 인한 로드 실패가 발생할 수 있으므로, 이에 대한 에러 처리 로직도 보완할 예정이다.

# references

https://helloinyong.tistory.com/297