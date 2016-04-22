<p>
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="font-size:18px"><strong>使用CSS3旋转DIV</strong></span>
</p>
<p>
	<span style="font-size:18px"><strong>&nbsp; &nbsp; &nbsp; </strong>参加某公司的前端工程师笔试，遇到以下问题。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;&nbsp;请完成以下填空，使得id为loading的div每1秒转1圈并无限循环。</span>
</p>
<pre code_snippet_id="1651069" snippet_file_name="blog_20160417_1_8235962" name="code" class="plain">&lt;html&gt;
&lt;head&gt;
&lt;style&gt;
 #loading{
   width:100px;
   height:100px;
   position:absolute;
   animation:circling__linear 0s __;
 }
 @__circling{
   from{
     transform:__;
   }
   to{
     transform:__;
   }
 }
&lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;div id=&quot;loading&quot;&gt;&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
<p>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; 我的实现方式：RotateDiv.html</span>
</p>
<pre code_snippet_id="1651069" snippet_file_name="blog_20160417_1_7587409" name="code" class="java">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;meta charset=&quot;UTF-8&quot;&gt;
  &lt;title&gt;旋转Div&lt;/title&gt;
  &lt;style&gt;
  #loading{
    width:400px;
    height:320px;
    background: url(gaoyuanyuan.png) no-repeat;
    position:absolute;
    animation:circling 1s linear 0s infinite;
  }

  @keyframes circling{
    from{
      transform:rotate(0deg);
    }
    to{
      transform:rotate(360deg);
    }
  }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;div id=&quot;loading&quot;&gt;&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; 实现效果截图：</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160417231400753?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
	</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; <strong>附录:</strong></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; </span><span style="font-size:18px">可以参考的其他资料：</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; <strong>1.纯HTML5+CSS3制作图片旋转：</strong><a target="_blank" href="http://www.jb51.net/css/419466.html">http://www.jb51.net/css/419466.html</a><br />
	</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp;&nbsp;-webkit-animation 是一个复合属性，定义如下：</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; -webkit-animation: name duration timing-function delay iteration_count direction;</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; name: 是 @-webkit-keyframes 中需要指定的方法，用来执行动画。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; duration: 动画一个周期执行的时长。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; timing-function: 动画执行的效果，可以是线性的，也可以是&quot;快速进入慢速出来&quot;等。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; delay: 动画延时执行的时长。 </span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; iteration_count: 动画循环执行次数，如果是infinite，则无限执行。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; direction: 动画执行方向。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp;@-webkit-keyframes 中的from和to 两个属性，就是指定动画执行的初始值和结束</span>值。
</p>
<p>
	&nbsp; <span style="font-size:18px">&nbsp; -webkit-animation-play-state:paused; 暂停动画的执行。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp;效果截图：</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<img src="http://img.blog.csdn.net/20160417231835161?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; 代码：</span>
</p>
<pre code_snippet_id="1651069" snippet_file_name="blog_20160417_2_4980878" name="code" class="html">    &lt;!DOCTYPE&nbsp;html&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &lt;html&nbsp;lang=&quot;en&quot;&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &lt;head&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;meta&nbsp;charset=&quot;UTF-8&quot;&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;title&gt;Document&lt;/title&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;style&nbsp;type=&quot;text/css&quot;&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#liu{&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;width:280px;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;height:&nbsp;279px;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;background:&nbsp;url(shishi.png)&nbsp;no-repeat;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;border-radius:140px;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-webkit-animation:run&nbsp;6s&nbsp;linear&nbsp;0s&nbsp;infinite;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#liu:hover{&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-webkit-animation-play-state:paused;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;@-webkit-keyframes&nbsp;run{&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;from{&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-webkit-transform:rotate(0deg);&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to{&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-webkit-transform:rotate(360deg);&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;/style&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &lt;/head&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &lt;body&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;div&nbsp;id=&quot;liu&quot;&gt;&lt;/div&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &lt;/body&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &lt;/html&gt;&nbsp;&nbsp; &nbsp;&nbsp;
    &nbsp;&nbsp;</pre>
<p>
</p>
<p>
	&nbsp; &nbsp; <span style="font-size:18px">&nbsp; <strong>2.</strong><span style="font-family:Arial; text-align:center"><strong>用CSS3让div立体3D的旋转：</strong><span style="font-family:Arial; text-align:center">柯乐义：<a target="_blank" href="http://keleyi.com/a/bjad/s89uo4t1.htm">http://keleyi.com/a/bjad/s89uo4t1.htm</a></span></span></span>
</p>
<p>
	<span style="font-size:18px"><span style="font-family:Arial; text-align:center">&nbsp; &nbsp; &nbsp; 柯兄方案</span><span style="font-family:Arial; text-align:center">的效果截图：</span></span>
</p>
<p>
	<span style="font-family:Arial">&nbsp; &nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160417232224996?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<p>
	<span style="font-size:18px"></span>
</p>
<p>
	<span style="font-family:Arial; text-align:center">&nbsp; &nbsp; <span style="font-size:18px">&nbsp;<strong>3.CSS3实现旋转的太极图（二）：只用1个DIV：<a target="_blank" href="http://www.cnblogs.com/huanlei/p/4031052.html">http://www.cnblogs.com/huanlei/p/4031052.html</a></strong></span></span>
</p>
<p>
	<span style="font-family:Arial; text-align:center"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;赵小磊的炫酷太极图，我重点推荐。</span></span>
</p>
<p>
	<span style="font-family:Arial; text-align:center"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;赵兄方案的效果截图：</span></span>
</p>
<p>
	<span style="font-family:Arial; text-align:center">&nbsp; &nbsp; &nbsp;&nbsp;<img src="http://img.blog.csdn.net/20160417232746587?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<p>
	<span style="font-family:Arial; text-align:center">&nbsp; &nbsp; <span style="font-size:18px">赵兄方案的代码：</span></span>
</p>
<blockquote style="margin:0 0 0 40px; border:none; padding:0px">
</blockquote>
<pre code_snippet_id="1651069" snippet_file_name="blog_20160417_3_4806937" name="code" class="html">&lt;!doctype html&gt;
&lt;html&gt;
&lt;head&gt;
&lt;meta charset=&quot;utf-8&quot;&gt;
&lt;title&gt;CSS3实现旋转的太极图（二）：只用1个DIV&lt;/title&gt;
&lt;style&gt;
/* 利用background-image实现左黑右白的圆，IE下测试不太理想 */
/* .box-taiji {width:400px;height:400px;position:relative;margin:30px auto;border-radius:400px;box-shadow:0 0 30px rgba(0,0,0,.5);background-image:linear-gradient(left, #000 50%, #fff 50%);background-image:-webkit-linear-gradient(left, #000 50%, #fff 50%);background-image:-moz-linear-gradient(left, #000 50%, #fff 50%);}
.box-taiji:before,
.box-taiji:after {position:absolute;content:&quot;&quot;;display:block;}
.box-taiji:before {width:200px;height:200px;top:0;left:100px;z-index:1;background-color:#fff;border-radius:50%;box-shadow:0 200px 0 #000;}
.box-taiji:after {width:60px;height:60px;top:70px;left:170px;z-index:2;background-color:#000;border-radius:50%;box-shadow:0 200px 0 #fff;}
 */

.box-taiji {width:0;height:400px;position:relative;margin:50px auto;border-left:200px solid #000;border-right:200px solid #fff;box-shadow:0 0 30px rgba(0,0,0,.5);border-radius:400px;animation:rotation 2.5s linear infinite;-webkit-animation:rotation 2.5s linear infinite;-moz-animation:rotation 2.5s linear infinite;}
.box-taiji:before,
.box-taiji:after {position:absolute;content:&quot;&quot;;display:block;}
.box-taiji:before {width:200px;height:200px;top:0;left:-100px;z-index:1;background-color:#fff;border-radius:50%;box-shadow:0 200px 0 #000;}
.box-taiji:after {width:60px;height:60px;top:70px;left:-30px;z-index:2;background-color:#000;border-radius:50%;box-shadow:0 200px 0 #fff;}
@keyframes rotation {
    0% {transform:rotate(0deg);}
    100% {transform:rotate(-360deg);}
}
@-webkit-keyframes rotation {
    0% {-webkit-transform:rotate(0deg);}
    100% {-webkit-transform:rotate(-360deg);}
}
@-moz-keyframes rotation {
    0% {-moz-transform:rotate(0deg);}
    100% {-moz-transform:rotate(-360deg);}
}
&lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;div class=&quot;box-taiji&quot;&gt;&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
<p>
	&nbsp; &nbsp; &nbsp;<span style="font-size:18px">&nbsp;<strong>4.旋转<span style="font-size:18px">3D</span>立方体</strong></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; 效果图：</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160422145627138?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
	</span><span style="font-size:18px"></span>
</p>
<pre code_snippet_id="1651069" snippet_file_name="blog_20160422_5_2798545" name="code" class="html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
&lt;meta charset=&quot;utf-8&quot; /&gt;
&lt;style&gt;
body {
    -webkit-perspective: 800px;
    perspective: 800px;
    -webkit-perspective-origin: 50%;
    perspective-origin: 50%;
}
.cube {
    display: inline-block;
    width: 100px;
    height: 100px;
    margin: 50px;
    -webkit-transform-style: preserve-3d;
    transform-style: preserve-3d;
    -webkit-animation: rotate 5s infinite;
    animation: rotate 5s infinite;
}
.cube &gt; div {
    position: absolute;
    width: 100%;
    height: 100%;
    box-shadow: inset 0 0 15px rgba(0, 0, 0, .2);
    background-color: rgba(255, 255, 255, .1);
    color: gray;
    font-size: 20px;
    line-height: 100px;
    text-align: center;
}
.front {
    -webkit-transform: translatez(50px);
    transform: translatez(50px);
}
.back {
    -webkit-transform: rotatey(180deg) translatez(50px);
    transform: rotatey(180deg) translatez(50px);
}
.right {
    -webkit-transform: rotatey(90deg) translatez(50px);
    transform: rotatey(90deg) translatez(50px);
}
.left {
    -webkit-transform: rotatey(-90deg) translatez(50px);
    transform: rotatey(-90deg) translatez(50px);
}
.top {
    -webkit-transform: rotatex(90deg) translatez(50px);
    transform: rotatex(90deg) translatez(50px);
}
.bottom {
    -webkit-transform: rotatex(-90deg) translatez(50px);
    transform: rotatex(-90deg) translatez(50px);
}
@-webkit-keyframes rotate {
    from {
        -webkit-transform: rotatey(0);
    }
    to {
        -webkit-transform: rotatey(360deg);
    }
}
@keyframes rotate {
    from {
        transform: rotatey(0);
    }
    to {
        transform: rotatey(360deg);
    }
}
.c1 &gt; div {
    -webkit-backface-visibility: visible;
    backface-visibility: visible;
}
.c2 &gt; div {
    -webkit-backface-visibility: hidden;
    backface-visibility: hidden;
}
&lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;div class=&quot;cube c1&quot;&gt;
    &lt;div class=&quot;front&quot;&gt;1&lt;/div&gt;
    &lt;div class=&quot;back&quot;&gt;2&lt;/div&gt;
    &lt;div class=&quot;right&quot;&gt;3&lt;/div&gt;
    &lt;div class=&quot;left&quot;&gt;4&lt;/div&gt;
    &lt;div class=&quot;top&quot;&gt;5&lt;/div&gt;
    &lt;div class=&quot;bottom&quot;&gt;6&lt;/div&gt;
&lt;/div&gt;

&lt;div class=&quot;cube c2&quot;&gt;
    &lt;div class=&quot;front&quot;&gt;1&lt;/div&gt;
    &lt;div class=&quot;back&quot;&gt;2&lt;/div&gt;
    &lt;div class=&quot;right&quot;&gt;3&lt;/div&gt;
    &lt;div class=&quot;left&quot;&gt;4&lt;/div&gt;
    &lt;div class=&quot;top&quot;&gt;5&lt;/div&gt;
    &lt;div class=&quot;bottom&quot;&gt;6&lt;/div&gt;
&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
<p>
	&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<span style="font-size:18px">每次挑战都是对自身的一次惊醒，发现不足时，要努力改正和提高。始终保持谦逊的态度对待学习，对待工作，对待生活。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp;&nbsp;</span><span style="font-family:微软雅黑; background-color:rgb(249,249,249)"><span style="font-size:18px">CSS3 教程：<a target="_blank" href="http://www.w3school.com.cn/css3/index.asp">http://www.w3school.com.cn/css3/index.asp</a></span></span>
</p>