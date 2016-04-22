<p>
	<span style="font-size:32px">&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<strong>CSS3绘制8种超炫的加载动画</strong></span>
</p>
<p>
	<span style="font-size:32px"><strong>&nbsp; &nbsp;&nbsp;</strong></span><span style="font-size:18px">逛前端开发网站的时候，偶尔发现一组非常炫酷的CSS3加载动画，遂迫不及待的做个Demo保存下来。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; 这些加载动画用到了CSS3的旋转transform属性，颜色透明度设置和伪元素操作等CSS技术。奇妙的组合，产生了意想不到的效果。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; <strong>1.上下起伏波动的加载动画：</strong></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<img src="http://img.blog.csdn.net/20160420212159215?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_1_2534068" name="code" class="css">  #loader1,
  #loader1:before,
  #loader1:after {
     background: #f2fa08;
     -webkit-animation: load1 1s infinite ease-in-out;
     animation: load1 1s infinite ease-in-out;
     width: 1em;
     height: 4em;
   }
   #loader1:before,
   #loader1:after {
     position: absolute;
     top: 0;
     content: '';
   }
   #loader1:before {
     left: -1.5em;
   }
   #loader1 {
     text-indent: -9999em;
     margin: 50px 50px;
     position: relative;
     float: left;
     font-size: 11px;
     -webkit-animation-delay: 0.16s;
     animation-delay: 0.16s;
   }
   #loader1:after {
     left: 1.5em;
     -webkit-animation-delay: 0.32s;
     animation-delay: 0.32s;
   }
   @-webkit-keyframes load1 {
     0%,
     80%,
     100% {
       box-shadow: 0 0 #f2fa08;
       height: 4em;
     }
     40% {
       box-shadow: 0 -2em #f2fa08;
       height: 5em;
     }
   }
   @keyframes load1 {
     0%,
     80%,
     100% {
       box-shadow: 0 0 #f2ff08;
       height: 4em;
     }
     40% {
       box-shadow: 0 -2em #f2ff08;
       height: 5em;
     }
   }</pre>
<span style="font-family:Arial">&nbsp; &nbsp;&nbsp;<span style="font-size:18px"><strong>2.类似弹簧效果的旋转加载动画：</strong></span></span>
<p>
</p>
<p>
	<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp;&nbsp;&nbsp;此处用到CSS3的<span style="line-height:30px"><span style="background-color:rgb(204,204,204)">transform</span>属性</span><span style="line-height:30px">。</span></span></span>
</p>
<p>
	<span style="line-height:30px"><span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp;CSS3的变形（<span style="background-color:rgb(204,204,204)">transform</span>）属性让元素在一个坐标系统中变形。这个属性包含一系列变形函数，可以移动、旋转和缩放元素。&nbsp;<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">transform</span>属性可用于内联元素和块元素。其默认值为<span style="background-color:rgb(204,204,204)">none</span>，表示不元素不进行变形。transform另一个属性值是一系列的&lt;<span style="background-color:rgb(204,204,204)">transform-function</span>&gt;。&lt;<span style="background-color:rgb(204,204,204)">transform-function</span>&gt;表示一个或多个变形函数，以空格分开；我们可以同时对一个元素进行变形的多种属性操作，如<span style="background-color:rgb(204,204,204)">rotate</span>、<span style="background-color:rgb(204,204,204)">scale</span>、<span style="background-color:rgb(204,204,204)">translate</span>等。以往我们叠加效果都是用逗号(“，”)隔开，但在<span style="background-color:rgb(204,204,204)">transform</span>中使用多个<span style="background-color:rgb(204,204,204)">transform-function</span>时却需要有空格隔开。<br />
	<span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:25.2px">&nbsp; ●&nbsp;</span><strong>2D transform常用的transform-function的功能:</strong><br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">transform</span>属性3D变形（<span style="background-color:rgb(204,204,204)">3D transform</span>）模块的一部分，也就是说所有的2D变形函数也包含于3D变形规范中。如此一来，CSS3变形中的函数根据不同的规范略有不同，下面列出的是变形中的2D和3D常用变形函数的功能，简单说明如下：&nbsp;</span></span>
</p>
<p>
	<span style="line-height:30px"><span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">translate()</span>：用来移动元素，可以根据X轴和Ｙ轴坐标重新定位元素位置。在此基础上有两个扩展函数：translateX()和translateY()。</span></span>
</p>
<p>
	<span style="line-height:30px"><span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">scale()</span>：用来缩小或放大元素，可以使用元素尺寸发生变化。在此基础上有两个扩展函数：scaleX()和scaleY()。 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">rotate()</span>：用来旋转元素。</span></span>
</p>
<p>
	<span style="line-height:30px"><span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">skew()</span>：用来让元素倾斜。在此基础上有两个扩展函数：skewX()和skewY()。</span></span>
</p>
<p>
	<span style="line-height:30px"><span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">matrix()</span>：定义矩阵变形，基于X轴和Y轴坐标重新定位元素位置。<br />
	<span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:25.2px">&nbsp;●&nbsp;</span><strong>3D transform常用的transform-function的功能:</strong><br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">translate3d()</span>：移元素元素，用来指定一个3D变形移动位移量。<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">translate()</span>：指定3Ｄ位移在Ｚ轴的位移量。<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">scale3d()</span>：用来缩放一个元素。<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">scaleZ()</span>:指定Z轴的缩放向量。<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">rotate3d()</span>：指定元素具有一个三维旋转的角度。<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">rotateX()</span>、<span style="background-color:rgb(204,204,204)">rotateY()</span>和<span style="background-color:rgb(204,204,204)">rotateZ()</span>：让元素具有一个旋转角度。<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">perspective()</span>：指定一个透视投影矩阵。<br />
	&nbsp; &nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)">matrix3d()</span>：定义矩阵变形。</span></span>
</p>
<p>
	<span style="line-height:30px"><span style="font-family:Arial; font-size:18px"><span style="background-color:rgb(255,255,255)"><span style="line-height:30px"><span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:25.2px">&nbsp; ●&nbsp;</span></span></span><span style="line-height:30px; background-color:rgb(255,255,255)"><strong>transform-origin</strong>属性用来设置变换的原点。示例中代表旋转中心。</span></span></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160420213106350?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_2_5074559" name="code" class="css">   #loader2,
   #loader2:before,
   #loader2:after {
     border-radius: 50%;
   }
   #loader2:before,
   #loader2:after {
      position: absolute;
      content: '';
   }
   #loader2:before {
     width: 5.2em;
     height: 10.2em;
     background: #ffffff;
     border-radius: 10.2em 0 0 10.2em;
     top: -0.1em;
     left: -0.1em;
     -webkit-transform-origin: 5.2em 5.1em;
     transform-origin: 5.2em 5.1em;
     -webkit-animation: load2 2s infinite ease 1.5s;
     animation: load2 2s infinite ease 1.5s;
    }
    #loader2 {
      font-size: 11px;
      text-indent: -99999em;
      margin: 20px 20px;
      position: relative;
      float: left;
      width: 10em;
      height: 10em;
      box-shadow: inset 0 0 0 1em #ff0f88;
    }
    #loader2:after {
      width: 5.2em;
      height: 10.2em;
      background: #ffffff;
      border-radius: 0 10.2em 10.2em 0;
      top: -0.1em;
      left: 5.1em;
      -webkit-transform-origin: 0px 5.1em;
      transform-origin: 0px 5.1em;
      -webkit-animation: load2 2s infinite ease;
      animation: load2 2s infinite ease;
     }
     @-webkit-keyframes load2 {
        0% {
          -webkit-transform: rotate(0deg);
          transform: rotate(0deg);
        }
        100% {
          -webkit-transform: rotate(360deg);
          transform: rotate(360deg);
        }
    }
    @keyframes load2 {
       0% {
         -webkit-transform: rotate(0deg);
         transform: rotate(0deg);
       }
       100% {
         -webkit-transform: rotate(360deg);
         transform: rotate(360deg);
       }
   }</pre>
&nbsp; &nbsp; &nbsp;<strong><span style="font-size:18px"> 3.大小不一的粒子旋转加载动画：</span></strong>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160420213126555?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_3_3820040" name="code" class="css">  #load3,
  #loader3 {
   font-size: 20px;
   margin: 80px 50px;
   float: left;
   width: 1em;
   height: 1em;
   border-radius: 50%;
   position: relative;
   text-indent: -9999em;
   -webkit-animation: load3 1.3s infinite linear;
   animation: load3 1.3s infinite linear;
  }
  @-webkit-keyframes load3 {
     0%,
     100% {
       box-shadow: 0em -3em 0 0.2em #aaff00, 2em -2em 0 0em #aaff00,
                   3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0em 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                   -3em 0 0 -0.5em #aaff00, -2em -2em 0 0em #aaff00;
     }
     12.5% {
       box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 0.2em #aaff00,
                   3em 0 0 0 #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                   -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     25% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 0em #aaff00,
                    3em 0 0 0.2em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     37.5% {
         box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                     3em 0 0 0 #aaff00, 2em 2em 0 0.2em #aaff00,
                     0 3em 0 0 #aaff00, -2em 2em 0 -0.5em #aaff00,
                     -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    50% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 0.2em #aaff00, -2em 2em 0 0 #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    62.5% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 0 #aaff00, -2em 2em 0 0.2em #aaff00,
                    -3em 0 0 0 #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    75% {
       box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                   3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                   -3em 0 0 0.2em #aaff00, -2em -2em 0 0 #aaff00;
    }
    87.5% {
       box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 -0.5em #aaff00,
                   3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                   -3em 0 0 0 #aaff00, -2em -2em 0 0.2em #aaff00;
    }
  }
  @keyframes load3 {
    0%,
    100% {
        box-shadow: 0 -3em 0 0.2em #aaff00, 2em -2em 0 0 #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 0 #aaff00;
    }
    12.5% {
        box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 0.2em #aaff00,
                    3em 0 0 0 #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    25% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 0 #aaff00,
                    3em 0 0 0.2em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    37.5% {
       box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                   3em 0 0 0 #aaff00, 2em 2em 0 0.2em #aaff00,
                   0 3em 0 0 #aaff00, -2em 2em 0 -0.5em #aaff00,
                   -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     50% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 0.2em #aaff00, -2em 2em 0 0 #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     62.5% {
         box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                     3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                     0 3em 0 0 #aaff00, -2em 2em 0 0.2em #aaff00,
                     -3em 0 0 0 #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    75% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                    -3em 0 0 0.2em #aaff00, -2em -2em 0 0 #aaff00;
     }
     87.5% {
         box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 -0.5em #aaff00,
                     3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                     0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                     -3em 0 0 0 #aaff00, -2em -2em 0 0.2em #aaff00;
    }
  }</pre>
&nbsp; &nbsp; &nbsp;<span style="font-size:18px">4.蛇形旋转加载动画：</span>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;&nbsp;<img src="http://img.blog.csdn.net/20160420213142601?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_4_4201724" name="code" class="css">  #loader4 {
    font-size: 10px;
    margin: 20px 20px;
    float: left;
    text-indent: -9999em;
    width: 11em;
    height: 11em;
    border-radius: 50%;
    background: #ffffff;
    background: -moz-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: -webkit-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: -o-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: -ms-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: linear-gradient(to right, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    position: relative;
    -webkit-animation: load4 1.4s infinite linear;
    animation: load4 1.4s infinite linear;
  }
  #loader4:before {
    width: 50%;
    height: 50%;
    background: #ff00ff;
    border-radius: 100% 0 0 0;
    position: absolute;
    top: 0;
    left: 0;
    content: '';
  }
  #loader4:after {
    background: #ffffff;
    width: 75%;
    height: 75%;
    border-radius: 50%;
    content: '';
    margin: auto;
    position: absolute;
    top: 0;
    left: 0;
    bottom: 0;
    right: 0;
  }
  @-webkit-keyframes load4 {
    0% {
      -webkit-transform: rotate(0deg);
      transform: rotate(0deg);
    }
    100% {
      -webkit-transform: rotate(360deg);
      transform: rotate(360deg);
    }
  }
  @keyframes load4 {
    0% {
      -webkit-transform: rotate(0deg);
      transform: rotate(0deg);
    }
    100% {
      -webkit-transform: rotate(360deg);
      transform: rotate(360deg);
    }
  }</pre>
&nbsp; &nbsp;<span style="font-size:18px">&nbsp;<strong>&nbsp;<span style="font-family:SimSun">5.大小相同，颜色深浅不一的粒子旋转动画：</span></strong></span>
<p>
</p>
<p>
	<span style="font-size:18px"><span style="font-family:SimSun">&nbsp; &nbsp;它是运用<span style="color:rgb(51,51,51); line-height:25.2px">CSS3的<span style="background-color:rgb(204,204,204)">border-radius</span>圆角属性、<span style="background-color:rgb(204,204,204)">box-shadow</span>阴影属性等属性制作出来的。</span></span></span>
</p>
<p>
</p>
<p>
	<span style="font-size:18px"><span style="font-family:SimSun"><span style="color:rgb(51,51,51); line-height:25.2px">&nbsp; &nbsp;</span></span><span style="color:rgb(51,51,51); line-height:25.2px"><span style="font-family:SimSun"><span style="background-color:rgb(204,204,204)">animation</span>属性设置的参数：</span></span></span>
</p>
<p>
	<span style="font-size:18px"><span style="color:rgb(51,51,51); line-height:25.2px">&nbsp; &nbsp; &nbsp; &nbsp;●&nbsp;设置对象所应用的动画名称：load5。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); line-height:25.2px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;●&nbsp;设置对象动画的持续时间：1.1s。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); line-height:25.2px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;●&nbsp;设置对象动画的过渡类型：</span></span>
</p>
<p>
	<span style="font-family:Arial; line-height:26px; color:rgb(51,51,51)"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">ease</span>：动画以低速开始，然后加快，在结束前变慢。</span></span>
</p>
<p>
	<span style="font-size:18px"><span style="color:rgb(51,51,51); font-family:Arial; line-height:26px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">linear</span>：匀速。</span></span>
</p>
<p>
	<span style="font-size:18px"><span style="color:rgb(51,51,51); font-family:Arial; line-height:26px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">ease-in</span>：动画以低速开始。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); font-family:Arial; line-height:26px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">ease-out</span>：动画以低速结束。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); font-family:Arial; line-height:26px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">ease-in-out</span>：动画以低速开始和结束，相对于<span style="background-color:rgb(204,204,204)">ease</span>缓慢，速度更均匀。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); font-family:Arial; line-height:26px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">step-start</span>：按<span style="background-color:rgb(204,204,204)">keyframes</span>设置逐帧显示，第一帧为<span style="background-color:rgb(204,204,204)">keyframes</span>设置的第一帧。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); font-family:Arial; line-height:26px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">step-end</span>：按keyframes设置逐帧显示，第一帧为样式的初始值。</span></span>
</p>
<p>
	<span style="font-size:18px"><span style="color:rgb(51,51,51); font-family:Arial; line-height:26px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span><span style="color:rgb(51,51,51); font-family:Arial; line-height:26px"><span style="background-color:rgb(204,204,204)">steps</span>(&lt;number&gt;[, [ start | end ] ]?)：把keyframes里设置的一帧等分为几帧，start为第一次显示第一帧，end第一次显示样式的初始值，例如：steps(4,start)。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); font-family:Arial; line-height:26px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">cubic-bezier</span>(&lt;number&gt;, &lt;number&gt;, &lt;number&gt;, &lt;number&gt;)：在 cubic-bezier 函数中自己的值。可能的值是从 0 到 1 的数值。贝兹曲线限制了首尾两控制点的位置，通过调整中间两控制点的位置可以灵活得到常用的动画效果。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); line-height:25.2px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; ●&nbsp;设置对象动画的循环次数：<span style="background-color:rgb(204,204,204)">infinite</span>（无限循环）。</span></span>
</p>
<p>
	<span style="color:rgb(51,51,51); line-height:25.2px"><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;将动画运行整个过程的分为0%，12.5%，25%，37.5%，50%，62.5%，75%，87.5%，<span style="color:rgb(51,51,51); font-size:18px; line-height:25.2px">100%这8个阶段，在不同的阶段运用颜色的透明度制作出不同的阴影效果。</span></span></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160420213200569?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_5_6219611" name="code" class="css"> #load5,
 #loader5 {
   margin: 80px 50px;
   float: left;
   font-size: 25px;
   width: 1em;
   height: 1em;
   border-radius: 50%;
   position: relative;
   text-indent: -9999em;
   -webkit-animation: load5 1.1s infinite ease;
   animation: load5 1.1s infinite ease;
 }
 @-webkit-keyframes load5 {
   0%,
   100% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 1), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.5), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7);
   }
   12.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.7), 1.8em -1.8em 0 0 rgba(128, 0, 255, 1),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.5);
   }
   25% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.5), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   37.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0em rgba(128, 0, 255, 0.5),
                  2.5em 0em 0 0 rgba(128, 0, 255, 0.7), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   50% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.7),
                  0 2.5em 0 0 rgba(128, 0, 255, 1), -1.8em 1.8em 0 0 rgba(128, 255, 0, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   62.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.5),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.7), -1.8em 1.8em 0 0 rgba(128, 0, 255, 1),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   75% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.5), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.7),
                   -2.6em 0 0 0 rgba(128, 0, 255, 1), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   87.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.5),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.7), -1.8em -1.8em 0 0 rgba(128, 0, 255, 1);
   }
 }
 @keyframes load5 {
   0%,
   100% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 1), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.5), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7);
   }
   12.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.7), 1.8em -1.8em 0 0 rgba(128, 0, 255, 1),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.5);
   }
   25% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.5), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   37.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0em rgba(128, 0, 255, 0.5),
                  2.5em 0em 0 0 rgba(128, 0, 255, 0.7), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   50% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.7),
                  0 2.5em 0 0 rgba(128, 0, 255, 1), -1.8em 1.8em 0 0 rgba(128, 255, 0, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   62.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.5),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.7), -1.8em 1.8em 0 0 rgba(128, 0, 255, 1),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   75% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.5), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.7),
                   -2.6em 0 0 0 rgba(128, 0, 255, 1), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   87.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.5),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.7), -1.8em -1.8em 0 0 rgba(128, 0, 255, 1);
   }
 }
</pre>
&nbsp; &nbsp; <span style="font-size:18px"><strong>&nbsp;6.粒子旋转伸缩加载动画：</strong></span>
<p>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; 运用CSS3的旋转Transform属性和动画的执行百分比制作而成。</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;&nbsp;<img src="http://img.blog.csdn.net/20160420213215416?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
	</span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_6_7473347" name="code" class="css"> #loader6 {
  margin: 60px 50px;
  float: left;
  font-size: 90px;
  text-indent: -9999em;
  overflow: hidden;
  width: 1em;
  height: 1em;
  border-radius: 50%;
  position: relative;
  -webkit-animation: load6 1.7s infinite ease;
  animation: load6 1.7s infinite ease;
 }
 @-webkit-keyframes load6 {
    0% {
      -webkit-transform: rotate(0deg);
      transform: rotate(0deg);
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                  -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                  -0.11em -0.83em 0 -0.477em #ff0000;
      }
    5%,
    95% {
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                  -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                  -0.11em -0.83em 0 -0.477em #ff0000;
    }
    30% {
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.51em -0.66em 0 -0.42em #ff0000,
                  -0.75em -0.36em 0 -0.44em #ff0000, -0.83em -0.03em 0 -0.46em #ff0000,
                  -0.81em 0.21em 0 -0.477em #ff0000;
    }
    55% {
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.29em -0.78em 0 -0.42em #ff0000,
                  -0.43em -0.72em 0 -0.44em #ff0000, -0.52em -0.65em 0 -0.46em #ff0000,
                  -0.57em -0.61em 0 -0.477em #ff0000;
    }
    100% {
      -webkit-transform: rotate(360deg);
      transform: rotate(360deg);
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                  -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                  -0.11em -0.83em 0 -0.477em #ff0000;
    }
 }
@keyframes load6 {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                -0.11em -0.83em 0 -0.477em #ff0000;
    }
  5%,
  95% {
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                -0.11em -0.83em 0 -0.477em #ff0000;
  }
  30% {
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.51em -0.66em 0 -0.42em #ff0000,
                -0.75em -0.36em 0 -0.44em #ff0000, -0.83em -0.03em 0 -0.46em #ff0000,
                -0.81em 0.21em 0 -0.477em #ff0000;
  }
  55% {
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.29em -0.78em 0 -0.42em #ff0000,
                -0.43em -0.72em 0 -0.44em #ff0000, -0.52em -0.65em 0 -0.46em #ff0000,
                -0.57em -0.61em 0 -0.477em #ff0000;
  }
  100% {
    -webkit-transform: rotate(360deg);
    transform: rotate(360deg);
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                -0.11em -0.83em 0 -0.477em #ff0000;
  }
}</pre>
&nbsp; &nbsp; &nbsp;<span style="font-size:18px"> 7.横向粒子变动加载动画：</span>
<p>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; 此处用到了CSS3动画<span style="font-family:Verdana,Arial,宋体; line-height:18px; background-color:rgb(204,204,204)">animation</span>属性<span style="font-family:Verdana,Arial,宋体; line-height:18px; background-color:rgb(255,255,255)">的</span><span style="font-family:Verdana,Arial,宋体; line-height:18px"><span style="background-color:rgb(204,204,204)">animation-fill-mode</span><span style="background-color:rgb(255,255,255)">属性和</span><span style="font-family:Verdana,Arial,宋体; line-height:18px"><span style="background-color:rgb(204,204,204)">animation-delay</span><span style="font-family:Verdana,Arial,宋体; line-height:18px; background-color:rgb(255,255,255)">属性。<br />
	</span></span></span></span><span style="font-size:18px"><span style="font-family:Verdana,Arial,宋体; line-height:18px"><span style="background-color:rgb(255,255,255)">&nbsp; &nbsp;</span><span style="font-size:18px; line-height:25.2px; background-color:rgb(255,255,255)">&nbsp;</span><span style="font-size:18px; line-height:25.2px; background-color:rgb(255,255,255)">●&nbsp;</span><span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:18px"><span style="background-color:rgb(204,204,204)">animation-fill-mode</span><span style="background-color:rgb(255,255,255)">属性</span></span><span style="background-color:rgb(255,255,255)">规定动画在播放之前或之后，其动画效果是否可见。<br />
	</span></span></span><span style="font-family:Verdana,Arial,宋体; line-height:18px; font-size:18px"><span style="background-color:rgb(255,255,255)">&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</span><span style="font-size:18px; background-color:rgb(204,204,204)">none</span><span style="font-size:18px; background-color:rgb(255,255,255)">：</span><span style="font-size:18px; background-color:rgb(255,255,255)">不改变默认行为。</span></span>
</p>
<p>
	<span style="font-family:Verdana,Arial,宋体; line-height:18px; font-size:18px"><span style="font-size:18px"><span style="background-color:rgb(255,255,255)">&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</span><span style="font-size:18px"><span style="background-color:rgb(204,204,204)">forwards</span><span style="background-color:rgb(255,255,255)">：</span><span style="font-size:18px; background-color:rgb(255,255,255)">当动画完成后，保持最后一个属性值（在最后一个关键帧中定义）。</span></span></span></span>
</p>
<p>
	<span style="font-family:Verdana,Arial,宋体; line-height:18px; font-size:18px"><span style="font-size:18px"><span style="font-size:18px"><span style="font-size:18px"><span style="background-color:rgb(255,255,255)">&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</span><span style="font-size:18px"><span style="background-color:rgb(204,204,204)">backwards</span><span style="background-color:rgb(255,255,255)">：</span><span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:18px; background-color:rgb(255,255,255)">在</span><span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:18px; background-color:rgb(204,204,204)">animation-delay</span><span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:18px; background-color:rgb(255,255,255)">所指定的一段时间内，在动画显示之前，应用开始属性值（在第一个关键帧</span></span></span></span></span></span>
</p>
<p>
	<span style="font-family:Verdana,Arial,宋体; line-height:18px; font-size:18px"><span style="font-size:18px"><span style="font-size:18px"><span style="font-size:18px"><span style="font-size:18px"><span style="font-family:Verdana,Arial,宋体; font-size:18px; line-height:18px; background-color:rgb(255,255,255)">中定义）。</span></span></span></span></span></span>
</p>
<p>
	<span style="font-family:Verdana,Arial,宋体"><span style="font-size:18px; line-height:18px"><span style="font-size:18px"><span style="background-color:rgb(255,255,255)">&nbsp; &nbsp; &nbsp; &nbsp;</span><span style="background-color:rgb(204,204,204)">both</span><span style="background-color:rgb(255,255,255)">：&nbsp;</span></span></span></span><span style="font-size:18px; line-height:18px; font-family:Verdana,Arial,宋体; background-color:rgb(255,255,255)">向前和向后填充模式都被应用。</span>
</p>
<p>
	<span style="line-height:18px; font-family:Verdana,Arial,宋体"><span style="font-size:18px; background-color:rgb(255,255,255)">&nbsp; &nbsp; &nbsp;</span><span style="font-family:Verdana,Arial,宋体; line-height:25.2px"><span style="font-size:18px"><span style="background-color:rgb(255,255,255)">● &nbsp;</span><span style="font-family:Verdana,Arial,宋体; line-height:18px; background-color:rgb(204,204,204)">animation-delay</span></span><span style="font-family:Verdana,Arial,宋体; line-height:18px"><span style="font-size:18px; background-color:rgb(255,255,255)">属性<span style="font-family:Verdana,Arial,宋体; line-height:18px">定义动画何时开始。该属性允许负值，示例中延迟0.16s执行动画。</span></span></span></span></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160420213221788?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
	</span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_7_363287" name="code" class="css">#loader7:before,
#loader7:after,
#loader7 {
  border-radius: 50%;
  width: 2.5em;
  height: 2.5em;
  -webkit-animation-fill-mode: both;
  animation-fill-mode: both;
  -webkit-animation: load7 1.8s infinite ease-in-out;
  animation: load7 1.8s infinite ease-in-out;
}
#loader7 {
  margin: 60px 50px;
  float: left;
  font-size: 10px;
  position: relative;
  text-indent: -9999em;
  -webkit-animation-delay: 0.16s;
  animation-delay: 0.16s;
}
#loader7:before {
  left: -3.5em;
}
#loader7:after {
  left: 3.5em;
  -webkit-animation-delay: 0.32s;
  animation-delay: 0.32s;
}
#loader7:before,
#loader7:after {
  content: '';
  position: absolute;
  top: 0;
}
@-webkit-keyframes load7 {
  0%,
  80%,
  100% {
    box-shadow: 0 2.5em 0 -1.3em #000000;
  }
  40% {
    box-shadow: 0 2.5em 0 0 #000000;
  }
}
@keyframes load7 {
  0%,
  80%,
  100% {
    box-shadow: 0 2.5em 0 -1.3em #000000;
  }
  40% {
    box-shadow: 0 2.5em 0 0 #000000;
  }
}</pre>
&nbsp; &nbsp; &nbsp;<span style="font-size:18px"><strong> 8.圆环旋转加载动画：</strong></span>
<p>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;&nbsp;<img src="http://img.blog.csdn.net/20160420213226244?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
	</span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_8_2173430" name="code" class="css">#loader8 {
  margin: 30px 50px;
  float: left;
  font-size: 10px;
  position: relative;
  text-indent: -9999em;
  border-top: 1.1em solid rgba(255, 128, 0, 0.2);
  border-right: 1.1em solid rgba(255, 128, 0, 0.2);
  border-bottom: 1.1em solid rgba(255, 128, 0, 0.2);
  border-left: 1.1em solid rgba(255, 128, 0, 1);
  -webkit-animation: load8 1.1s infinite linear;
  animation: load8 1.1s infinite linear;
}
#loader8,
#loader8:after {
  border-radius: 50%;
  width: 10em;
  height: 10em;
}
@-webkit-keyframes load8 {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
  }
  100% {
    -webkit-transform: rotate(360deg);
    transform: rotate(360deg);
  }
}
@keyframes load8 {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
  }
  100% {
    -webkit-transform: rotate(360deg);
    transform: rotate(360deg);
  }
}</pre>
&nbsp; &nbsp; &nbsp;<span style="font-size:18px">完整的示例Demo：</span>
<p>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160420225648087?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
	</span>
</p>
<pre code_snippet_id="1655143" snippet_file_name="blog_20160420_9_1475319" name="code" class="html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;meta charset=&quot;UTF-8&quot;&gt;
  &lt;title&gt;CSS3绘制加载动画&lt;/title&gt;
  &lt;style&gt;
  #loader1,
  #loader1:before,
  #loader1:after {
     background: #f2fa08;
     -webkit-animation: load1 1s infinite ease-in-out;
     animation: load1 1s infinite ease-in-out;
     width: 1em;
     height: 4em;
   }
   #loader1:before,
   #loader1:after {
     position: absolute;
     top: 0;
     content: '';
   }
   #loader1:before {
     left: -1.5em;
   }
   #loader1 {
     text-indent: -9999em;
     margin: 50px 50px;
     position: relative;
     float: left;
     font-size: 11px;
     -webkit-animation-delay: 0.16s;
     animation-delay: 0.16s;
   }
   #loader1:after {
     left: 1.5em;
     -webkit-animation-delay: 0.32s;
     animation-delay: 0.32s;
   }
   @-webkit-keyframes load1 {
     0%,
     80%,
     100% {
       box-shadow: 0 0 #f2fa08;
       height: 4em;
     }
     40% {
       box-shadow: 0 -2em #f2fa08;
       height: 5em;
     }
   }
   @keyframes load1 {
     0%,
     80%,
     100% {
       box-shadow: 0 0 #f2ff08;
       height: 4em;
     }
     40% {
       box-shadow: 0 -2em #f2ff08;
       height: 5em;
     }
   }

   #loader2,
   #loader2:before,
   #loader2:after {
     border-radius: 50%;
   }
   #loader2:before,
   #loader2:after {
      position: absolute;
      content: '';
   }
   #loader2:before {
     width: 5.2em;
     height: 10.2em;
     background: #ffffff;
     border-radius: 10.2em 0 0 10.2em;
     top: -0.1em;
     left: -0.1em;
     -webkit-transform-origin: 5.2em 5.1em;
     transform-origin: 5.2em 5.1em;
     -webkit-animation: load2 2s infinite ease 1.5s;
     animation: load2 2s infinite ease 1.5s;
    }
    #loader2 {
      font-size: 11px;
      text-indent: -99999em;
      margin: 20px 20px;
      position: relative;
      float: left;
      width: 10em;
      height: 10em;
      box-shadow: inset 0 0 0 1em #ff0f88;
    }
    #loader2:after {
      width: 5.2em;
      height: 10.2em;
      background: #ffffff;
      border-radius: 0 10.2em 10.2em 0;
      top: -0.1em;
      left: 5.1em;
      -webkit-transform-origin: 0px 5.1em;
      transform-origin: 0px 5.1em;
      -webkit-animation: load2 2s infinite ease;
      animation: load2 2s infinite ease;
     }
     @-webkit-keyframes load2 {
        0% {
          -webkit-transform: rotate(0deg);
          transform: rotate(0deg);
        }
        100% {
          -webkit-transform: rotate(360deg);
          transform: rotate(360deg);
        }
    }
    @keyframes load2 {
       0% {
         -webkit-transform: rotate(0deg);
         transform: rotate(0deg);
       }
       100% {
         -webkit-transform: rotate(360deg);
         transform: rotate(360deg);
       }
   }

  #load3,
  #loader3 {
   font-size: 20px;
   margin: 80px 50px;
   float: left;
   width: 1em;
   height: 1em;
   border-radius: 50%;
   position: relative;
   text-indent: -9999em;
   -webkit-animation: load3 1.3s infinite linear;
   animation: load3 1.3s infinite linear;
  }
  @-webkit-keyframes load3 {
     0%,
     100% {
       box-shadow: 0em -3em 0 0.2em #aaff00, 2em -2em 0 0em #aaff00,
                   3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0em 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                   -3em 0 0 -0.5em #aaff00, -2em -2em 0 0em #aaff00;
     }
     12.5% {
       box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 0.2em #aaff00,
                   3em 0 0 0 #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                   -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     25% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 0em #aaff00,
                    3em 0 0 0.2em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     37.5% {
         box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                     3em 0 0 0 #aaff00, 2em 2em 0 0.2em #aaff00,
                     0 3em 0 0 #aaff00, -2em 2em 0 -0.5em #aaff00,
                     -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    50% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 0.2em #aaff00, -2em 2em 0 0 #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    62.5% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 0 #aaff00, -2em 2em 0 0.2em #aaff00,
                    -3em 0 0 0 #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    75% {
       box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                   3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                   -3em 0 0 0.2em #aaff00, -2em -2em 0 0 #aaff00;
    }
    87.5% {
       box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 -0.5em #aaff00,
                   3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                   0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                   -3em 0 0 0 #aaff00, -2em -2em 0 0.2em #aaff00;
    }
  }
  @keyframes load3 {
    0%,
    100% {
        box-shadow: 0 -3em 0 0.2em #aaff00, 2em -2em 0 0 #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 0 #aaff00;
    }
    12.5% {
        box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 0.2em #aaff00,
                    3em 0 0 0 #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    25% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 0 #aaff00,
                    3em 0 0 0.2em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 -0.5em #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    37.5% {
       box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                   3em 0 0 0 #aaff00, 2em 2em 0 0.2em #aaff00,
                   0 3em 0 0 #aaff00, -2em 2em 0 -0.5em #aaff00,
                   -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     50% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 0 #aaff00,
                    0 3em 0 0.2em #aaff00, -2em 2em 0 0 #aaff00,
                    -3em 0 0 -0.5em #aaff00, -2em -2em 0 -0.5em #aaff00;
     }
     62.5% {
         box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                     3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                     0 3em 0 0 #aaff00, -2em 2em 0 0.2em #aaff00,
                     -3em 0 0 0 #aaff00, -2em -2em 0 -0.5em #aaff00;
    }
    75% {
        box-shadow: 0 -3em 0 -0.5em #aaff00, 2em -2em 0 -0.5em #aaff00,
                    3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                    0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                    -3em 0 0 0.2em #aaff00, -2em -2em 0 0 #aaff00;
     }
     87.5% {
         box-shadow: 0 -3em 0 0 #aaff00, 2em -2em 0 -0.5em #aaff00,
                     3em 0 0 -0.5em #aaff00, 2em 2em 0 -0.5em #aaff00,
                     0 3em 0 -0.5em #aaff00, -2em 2em 0 0 #aaff00,
                     -3em 0 0 0 #aaff00, -2em -2em 0 0.2em #aaff00;
    }
  }

  #loader4 {
    font-size: 10px;
    margin: 20px 20px;
    float: left;
    text-indent: -9999em;
    width: 11em;
    height: 11em;
    border-radius: 50%;
    background: #ffffff;
    background: -moz-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: -webkit-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: -o-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: -ms-linear-gradient(left, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    background: linear-gradient(to right, #ff00ff 10%, rgba(255, 255, 255, 0) 42%);
    position: relative;
    -webkit-animation: load4 1.4s infinite linear;
    animation: load4 1.4s infinite linear;
  }
  #loader4:before {
    width: 50%;
    height: 50%;
    background: #ff00ff;
    border-radius: 100% 0 0 0;
    position: absolute;
    top: 0;
    left: 0;
    content: '';
  }
  #loader4:after {
    background: #ffffff;
    width: 75%;
    height: 75%;
    border-radius: 50%;
    content: '';
    margin: auto;
    position: absolute;
    top: 0;
    left: 0;
    bottom: 0;
    right: 0;
  }
  @-webkit-keyframes load4 {
    0% {
      -webkit-transform: rotate(0deg);
      transform: rotate(0deg);
    }
    100% {
      -webkit-transform: rotate(360deg);
      transform: rotate(360deg);
    }
  }
  @keyframes load4 {
    0% {
      -webkit-transform: rotate(0deg);
      transform: rotate(0deg);
    }
    100% {
      -webkit-transform: rotate(360deg);
      transform: rotate(360deg);
    }
  }

 #load5,
 #loader5 {
   margin: 80px 50px;
   float: left;
   font-size: 25px;
   width: 1em;
   height: 1em;
   border-radius: 50%;
   position: relative;
   text-indent: -9999em;
   -webkit-animation: load5 1.1s infinite ease;
   animation: load5 1.1s infinite ease;
 }
 @-webkit-keyframes load5 {
   0%,
   100% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 1), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.5), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7);
   }
   12.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.7), 1.8em -1.8em 0 0 rgba(128, 0, 255, 1),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.5);
   }
   25% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.5), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   37.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0em rgba(128, 0, 255, 0.5),
                  2.5em 0em 0 0 rgba(128, 0, 255, 0.7), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   50% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.7),
                  0 2.5em 0 0 rgba(128, 0, 255, 1), -1.8em 1.8em 0 0 rgba(128, 255, 0, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   62.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.5),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.7), -1.8em 1.8em 0 0 rgba(128, 0, 255, 1),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   75% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.5), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.7),
                   -2.6em 0 0 0 rgba(128, 0, 255, 1), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   87.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.5),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.7), -1.8em -1.8em 0 0 rgba(128, 0, 255, 1);
   }
 }
 @keyframes load5 {
   0%,
   100% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 1), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.5), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7);
   }
   12.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.7), 1.8em -1.8em 0 0 rgba(128, 0, 255, 1),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.5);
   }
   25% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.5), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.7),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   37.5% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0em rgba(128, 0, 255, 0.5),
                  2.5em 0em 0 0 rgba(128, 0, 255, 0.7), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                  0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   50% {
      box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                  2.5em 0 0 0 rgba(128, 0, 255, 0.5), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.7),
                  0 2.5em 0 0 rgba(128, 0, 255, 1), -1.8em 1.8em 0 0 rgba(128, 255, 0, 0.2),
                  -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   62.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.5),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.7), -1.8em 1.8em 0 0 rgba(128, 0, 255, 1),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.2), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   75% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.5), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.7),
                   -2.6em 0 0 0 rgba(128, 0, 255, 1), -1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2);
   }
   87.5% {
       box-shadow: 0 -2.6em 0 0 rgba(128, 0, 255, 0.2), 1.8em -1.8em 0 0 rgba(128, 0, 255, 0.2),
                   2.5em 0 0 0 rgba(128, 0, 255, 0.2), 1.75em 1.75em 0 0 rgba(128, 0, 255, 0.2),
                   0 2.5em 0 0 rgba(128, 0, 255, 0.2), -1.8em 1.8em 0 0 rgba(128, 0, 255, 0.5),
                   -2.6em 0 0 0 rgba(128, 0, 255, 0.7), -1.8em -1.8em 0 0 rgba(128, 0, 255, 1);
   }
 }

#loader6 {
  margin: 60px 50px;
  float: left;
  font-size: 90px;
  text-indent: -9999em;
  overflow: hidden;
  width: 1em;
  height: 1em;
  border-radius: 50%;
  position: relative;
  -webkit-animation: load6 1.7s infinite ease;
  animation: load6 1.7s infinite ease;
 }
 @-webkit-keyframes load6 {
    0% {
      -webkit-transform: rotate(0deg);
      transform: rotate(0deg);
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                  -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                  -0.11em -0.83em 0 -0.477em #ff0000;
      }
    5%,
    95% {
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                  -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                  -0.11em -0.83em 0 -0.477em #ff0000;
    }
    30% {
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.51em -0.66em 0 -0.42em #ff0000,
                  -0.75em -0.36em 0 -0.44em #ff0000, -0.83em -0.03em 0 -0.46em #ff0000,
                  -0.81em 0.21em 0 -0.477em #ff0000;
    }
    55% {
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.29em -0.78em 0 -0.42em #ff0000,
                  -0.43em -0.72em 0 -0.44em #ff0000, -0.52em -0.65em 0 -0.46em #ff0000,
                  -0.57em -0.61em 0 -0.477em #ff0000;
    }
    100% {
      -webkit-transform: rotate(360deg);
      transform: rotate(360deg);
      box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                  -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                  -0.11em -0.83em 0 -0.477em #ff0000;
    }
 }
@keyframes load6 {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                -0.11em -0.83em 0 -0.477em #ff0000;
    }
  5%,
  95% {
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                -0.11em -0.83em 0 -0.477em #ff0000;
  }
  30% {
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.51em -0.66em 0 -0.42em #ff0000,
                -0.75em -0.36em 0 -0.44em #ff0000, -0.83em -0.03em 0 -0.46em #ff0000,
                -0.81em 0.21em 0 -0.477em #ff0000;
  }
  55% {
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.29em -0.78em 0 -0.42em #ff0000,
                -0.43em -0.72em 0 -0.44em #ff0000, -0.52em -0.65em 0 -0.46em #ff0000,
                -0.57em -0.61em 0 -0.477em #ff0000;
  }
  100% {
    -webkit-transform: rotate(360deg);
    transform: rotate(360deg);
    box-shadow: -0.11em -0.83em 0 -0.4em #ff0000, -0.11em -0.83em 0 -0.42em #ff0000,
                -0.11em -0.83em 0 -0.44em #ff0000, -0.11em -0.83em 0 -0.46em #ff0000,
                -0.11em -0.83em 0 -0.477em #ff0000;
  }
}

#loader7:before,
#loader7:after,
#loader7 {
  border-radius: 50%;
  width: 2.5em;
  height: 2.5em;
  -webkit-animation-fill-mode: both;
  animation-fill-mode: both;
  -webkit-animation: load7 1.8s infinite ease-in-out;
  animation: load7 1.8s infinite ease-in-out;
}
#loader7 {
  margin: 60px 50px;
  float: left;
  font-size: 10px;
  position: relative;
  text-indent: -9999em;
  -webkit-animation-delay: 0.16s;
  animation-delay: 0.16s;
}
#loader7:before {
  left: -3.5em;
}
#loader7:after {
  left: 3.5em;
  -webkit-animation-delay: 0.32s;
  animation-delay: 0.32s;
}
#loader7:before,
#loader7:after {
  content: '';
  position: absolute;
  top: 0;
}
@-webkit-keyframes load7 {
  0%,
  80%,
  100% {
    box-shadow: 0 2.5em 0 -1.3em #000000;
  }
  40% {
    box-shadow: 0 2.5em 0 0 #000000;
  }
}
@keyframes load7 {
  0%,
  80%,
  100% {
    box-shadow: 0 2.5em 0 -1.3em #000000;
  }
  40% {
    box-shadow: 0 2.5em 0 0 #000000;
  }
}

#loader8 {
  margin: 30px 50px;
  float: left;
  font-size: 10px;
  position: relative;
  text-indent: -9999em;
  border-top: 1.1em solid rgba(255, 128, 0, 0.2);
  border-right: 1.1em solid rgba(255, 128, 0, 0.2);
  border-bottom: 1.1em solid rgba(255, 128, 0, 0.2);
  border-left: 1.1em solid rgba(255, 128, 0, 1);
  -webkit-animation: load8 1.1s infinite linear;
  animation: load8 1.1s infinite linear;
}
#loader8,
#loader8:after {
  border-radius: 50%;
  width: 10em;
  height: 10em;
}
@-webkit-keyframes load8 {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
  }
  100% {
    -webkit-transform: rotate(360deg);
    transform: rotate(360deg);
  }
}
@keyframes load8 {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
  }
  100% {
    -webkit-transform: rotate(360deg);
    transform: rotate(360deg);
  }
}
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;div id=&quot;loader1&quot; &gt;&lt;/div&gt;
  &lt;div id=&quot;loader2&quot; &gt;&lt;/div&gt;
  &lt;div id=&quot;loader3&quot; &gt;&lt;/div&gt;
  &lt;div id=&quot;loader4&quot; &gt;&lt;/div&gt;
  &lt;div id=&quot;loader5&quot; &gt;&lt;/div&gt;
  &lt;div id=&quot;loader6&quot; &gt;&lt;/div&gt;
  &lt;div id=&quot;loader7&quot; &gt;&lt;/div&gt;
  &lt;div id=&quot;loader8&quot; &gt;&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;</pre>
<p>
</p>
<p>
	&nbsp; &nbsp; &nbsp; &nbsp;<span style="font-size:18px"> 参考文档：</span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a target="_blank" href="http://www.webhek.com/misc/css-loaders">http://www.webhek.com/misc/css-loaders</a></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a target="_blank" href="http://www.w3cplus.com/css3/transform-origin.html">http://www.w3cplus.com/css3/transform-origin.html</a></span>
</p>
<p>
	<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a target="_blank" href="http://www.w3school.com.cn/css3/css3_animation.asp">http://www.w3school.com.cn/css3/css3_animation.asp</a></span>
</p>
