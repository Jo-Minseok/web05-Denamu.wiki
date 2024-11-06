<html>
<body>
<!--StartFragment--><h2>1. React Testing Library 설치</h2>
<pre><code class="language-jsx">npm install @testing-library/react @testing-library/jest-dom
</code></pre>
<h2>2. 테스트 환경 설정</h2>
<ul>
<li>
<p>create-react-app으로 프로젝트 생성시 아래의 라이브러리 설치 불필요</p>
<p>→ 자동으로 설치되어있음</p>
</li>
</ul>
<pre><code class="language-jsx">npm install vitest @vitejs/plugin-react
</code></pre>
<ul>
<li>vite.config.tx 파일에 아래의 내용을 추가한다</li>
</ul>
<pre><code class="language-jsx">import { defineConfig } from &quot;vite&quot;;
import react from &quot;@vitejs/plugin-react&quot;;
import { configDefaults } from &quot;vitest/config&quot;;

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: &quot;jsdom&quot;,
    setupFiles: &quot;./src/setupTests.ts&quot;,
  },
});

</code></pre>
<ul>
<li>src디렉토리에 setupTests.ts파일을 생성하고 테스트 환경을 구성한다.</li>
</ul>
<pre><code class="language-jsx">import '@testing-library/jest-dom';
</code></pre>
<h2>테스트 파일 작성</h2>
<ul>
<li>기본적으로 테스트 파일은 <code>.test.tsx</code> 로 작성하며 각 컴포넌트와 같은 디렉토리에 배치한다.</li>
</ul>
<pre><code class="language-jsx">import { render, screen } from &quot;@testing-library/react&quot;;
import { test, expect } from &quot;vitest&quot;;
import App from &quot;./App&quot;;

test(&quot;renders App component&quot;, () =&gt; {
  render(&lt;App /&gt;);
  const headingElement = screen.getByText(/hello world/i);
  expect(headingElement).toBeInTheDocument();
});

</code></pre>
<ul>
<li><code>render</code> : 컴포넌트를 가상돔에 렌더링한다.</li>
<li><code>screen.getByText</code> : 함수인자로 넘겨준 텍스트를 기준으로 요소를 찾는다.</li>
<li><code>expect(headingElement).toBeInTheDocument()</code> : 요소가 문서에 존재하는지 확인한다.</li>
</ul>
<h2>테스트 실행</h2>
<pre><code class="language-jsx">npx vitest
</code></pre>
<p>또는 package.json에 스크립트를 추가해서 실행가능</p>
<pre><code class="language-jsx">&quot;scripts&quot;: {
  &quot;test&quot;: &quot;vitest&quot;
}
</code></pre>
<ul>
<li>vite기본 어플리케이션으로 테스트 진행</li>
</ul>
<pre><code class="language-jsx">npm create vite@latest
</code></pre>
<p><img src="https://github.com/user-attachments/assets/852db166-9d4b-4c14-a2f0-91e8d6aac646" alt="image.png"></p>

요소 | 테스트
-- | --
h1 | Vite + React라는 텍스트가 렌더링 되었는가?
button | 버튼 내부에 count is 0이 렌더링 되었는가?
p | 가장 아래쪽 p에 Click on the… 가 렌더링 되었는가?


<pre><code class="language-jsx">import { render, screen, within } from &quot;@testing-library/react&quot;;
import { test, expect } from &quot;vitest&quot;;
import App from &quot;./App&quot;;

test(&quot;Test Header&quot;, () =&gt; {
  render(&lt;App /&gt;);
  const headingElement = screen.getByRole(&quot;heading&quot;, { name: &quot;Vite + React&quot; });
  expect(headingElement).toBeInTheDocument();
});
test(&quot;Test Button&quot;, () =&gt; {
  render(&lt;App /&gt;);
  const buttonElement = screen.getByRole(&quot;button&quot;, { name: &quot;count is 0&quot; });
  expect(buttonElement).toBeInTheDocument();
});
test(&quot;Test Text&quot;, () =&gt; {
  const { container } = render(&lt;App /&gt;);
  const learnMoreElement = container.querySelector(&quot;.read-the-docs&quot;);
  const learnMoreText = within(learnMoreElement).getByText(
    /Click on the Vite and React/i
  );
  expect(learnMoreElement).toBeInTheDocument();
});

</code></pre>
<ul>
<li>각 테스트케이스 별로 test 함수를 이용하여 테스트 진행
<ul>
<li>it함수와 동일한 기능을 수행</li>
<li>각 테스트마다 별도의 작업이 필요하므로 render는 따로 진행</li>
</ul>
</li>
<li>getByRole을 이용하여 특정 태그를 기준으로 name에 있는 텍스트가 렌더링 되었나 검사
<ul>
<li>getByText를 이용하면 문서 전체에 특정 텍스트가 있나 검사를 진행함</li>
</ul>
</li>
<li>name안에 string 형식으로 적게 되면 문자열의 텍스트와 렌더링된 텍스트가 완전히 일치해야 통과</li>
<li>정규표현식으로 적게 되면 포함관계가 되어 해당 텍스트가 포함된다면 통과</li>
<li>특정 className이나 id를 가진 태그를 테스트 하고 싶다면 querySelector를 이용하여 요소를 변수에 저장하고 <code>within</code> 함수를 사용해서 테스트 진행</li>
</ul>
<p><img src="https://github.com/user-attachments/assets/61f5882c-61e8-4e6b-baf1-ddad7ab1d6c6" alt="image.png"></p>
<h2>동적 테스트</h2>
<ul>
<li>위에 진행한 테스트는 렌더링시 변화가 없는 환경에서 텍스트가 있는지 검사했음</li>
<li>사용자 이벤트에 따라 페이지가 동작하는지도 검사를 진행해야함</li>
</ul>
<pre><code class="language-jsx">import { render, screen, fireEvent } from &quot;@testing-library/react&quot;;
import { test, expect } from &quot;vitest&quot;;
import App from &quot;./App&quot;;
test(&quot;Counter increases on button click&quot;, () =&gt; {
  render(&lt;App /&gt;);

  const button = screen.getByRole(&quot;button&quot;, { name: /count is/i });
  expect(button).toHaveTextContent(&quot;count is 0&quot;);

  fireEvent.click(button);
  expect(button).toHaveTextContent(&quot;count is 1&quot;);

  fireEvent.click(button);
  expect(button).toHaveTextContent(&quot;count is 2&quot;);
});

</code></pre>
<ul>
<li>getByRole함수를 사용하여 버튼 요소를 잡아냄</li>
<li>초기 렌더링시에 count is 0이 렌더링 된다</li>
<li>fireEvent메서드를 이용해 버튼을 클릭하며 이후 텍스트가 바뀌는지 검사를 진행한다</li>
</ul>
<!-- notionvc: 9c3b163e-27ad-4684-9188-2b40a6f34892 --><!--EndFragment-->
</body>
</html>