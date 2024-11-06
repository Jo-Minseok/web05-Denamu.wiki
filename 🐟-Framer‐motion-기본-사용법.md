<html>
<body>
<!--StartFragment--><h2><code>framer-motion</code> 설치</h2>
<pre><code class="language-jsx">npm install framer-motion
</code></pre>
<h2><code>motion</code> 컴포넌트</h2>
<ul>
<li>framer-motion에서는 motion컴포넌트를 이용하여 애니메이션을 적용한다.</li>
<li>기본적으로 html 태그와 동일하게 사용할 수 있다.</li>
</ul>
<pre><code class="language-jsx">import { motion } from 'framer-motion';

function App() {
  return (
    &lt;motion.div
      animate={{ x: 100 }}
      transition={{ duration: 0.5 }}
      style={{ width: 100, height: 100, backgroundColor: 'red' }}
    /&gt;
  );
}

export default App;
</code></pre>
<h2><code>초기상태</code> &amp; <code>애니메이션</code> 정의</h2>
<pre><code class="language-jsx">&lt;motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 1 }}
&gt;
  Hello, Denamu
&lt;/motion.div&gt;

</code></pre>
<ul>
<li>
<p><code>initial</code> : 초기 상태값을 정의한다. 위의 예시에는 opacity를 0으로 해서 서서히 나타나도록 한다.</p>
</li>
<li>
<p><code>animate</code> : 최종 상태값을 정의한다</p>
</li>
<li>
<p><code>transition</code> : 애니메이션의 전환 방식을 정의한다</p>

duration | 애니메이션이 진행되는 시간(ms)
-- | --
delay | 애니메이션이 시작되기 전 대기시간(ms)
ease | 애니메이션 실행 가속도(easeIn, easeOut, easeInOut)
type | 애니메이션 진행 방식(spring tween)
repeat | 애니메이션 반복 횟수(infinity)
repeatType | 애니메이션 반복 방식(loop, mirror, reverse)


</li>
</ul>
<h2><code>hover</code> &amp; <code>tap</code> 시 애니메이션</h2>
<pre><code class="language-jsx">&lt;motion.button
  whileHover={{ scale: 1.2 }}
  whileTap={{ scale: 0.9 }}
&gt;
  클릭!
&lt;/motion.button&gt;
</code></pre>
<ul>
<li><code>whileHover</code> : 마우스가 요소 위에 올라왔을 때 애니메이션을 정의한다.</li>
<li><code>whileTap</code> : 요소를 클릭할 때 애니메이션을 정의한다.</li>
</ul>
<h2><code>Variants</code> 를 이용해 복잡한 애니메이션 관리</h2>
<pre><code class="language-jsx">const boxVariants = {
  hidden: { opacity: 0, x: -100 },
  visible: { opacity: 1, x: 0 },
};

&lt;motion.div
  variants={boxVariants}
  initial=&quot;hidden&quot;
  animate=&quot;visible&quot;
  transition={{ duration: 1 }}
&gt;
  Hello, Denamu
&lt;/motion.div&gt;

</code></pre>
<ul>
<li><code>variants</code> 를 객체 형태로 미리 정의하고 motion태그에 넣어주므로써 복잡한 애니메이션도 구현이 가능하다.</li>
</ul>
<!-- notionvc: 08398c47-3257-460a-8648-72469fe65bbd --><!--EndFragment-->
</body>
</html>