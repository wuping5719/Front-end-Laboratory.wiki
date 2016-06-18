<p>
	<strong><span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;CSS3颜色渐变模式总结</span></strong>
</p>
<p>
	<span style="font-size:18px"><strong>&nbsp; &nbsp; 1.</strong><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px"><strong>线性渐变：<span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px">linear-gradient</span></strong></span></span>
</p>
<p>
	<span style="line-height:22.1px"><span style="line-height:22.1px"><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; font-size:18px">&nbsp; &nbsp;</span><span style="font-size:18px"><span style="font-family:SimSun">语法：</span><span style="font-family:Arial"><span style="line-height:22.1px">&lt;linear-gradient&gt;</span><span style="line-height:22.1px">&nbsp;= linear-gradient([ [ &lt;angle&gt;</span><span style="line-height:22.1px">&nbsp;| to &lt;side-or-corner</span><span style="line-height:22.1px">] ,]? &lt;color-start&gt;</span><span style="line-height:22.1px">[, &lt;color-end&gt;</span><span style="line-height:22.1px">]+)</span></span></span></span></span>
</p>
<p>
	<span style="font-family:Arial"><span style="font-size:18px"><span style="line-height:22.1px"><span style="line-height:22.1px"><span style="line-height:22.1px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</span></span></span><span style="line-height:22.1px">&lt;side-or-corner&gt;</span><span style="line-height:22.1px">&nbsp;= [left | right] || [top | bottom]</span></span><span style="line-height:22.1px"><span style="line-height:22.1px"><span style="line-height:22.1px"></span></span></span></span>
</p>
<p id="color-stop" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
	<span style="font-size:18px"><span style="font-family:Arial">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;color-start|end&gt;&nbsp;= &lt;color&gt;[ &lt;length&gt;|&lt;percentage&gt;]?</span></span>
</p>
<p id="color-stop" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
	<span style="font-family:Arial; font-size:18px; color:#333333">&nbsp; &nbsp; <span style="background-color:rgb(255,255,255)">&nbsp;</span></span><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px; background-color:rgb(255,255,255)"><span style="font-size:18px">下述值用来表示渐变的方向，可以使用角度或者关键字来设置：</span></span><span style="font-size:18px"></span>
</p>
<dl style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px; zoom:1; overflow:hidden; line-height:22.1px">
	<dt style="clear:left; float:left">
		&nbsp; <span style="font-size:18px">&nbsp; <span style="font-family:Arial; line-height:22.1px; background-color:rgb(204,204,204)">&lt;angle&gt;</span>：</span>
	</dt>
	<dd style="margin:0px; padding:0px">
		<span style="font-size:18px">用角度值指定渐变的方向（或角度）。</span>
	</dd>
	<dt style="clear:left; float:left">
		<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; to left：</span>
	</dt>
	<dd style="margin:0px; padding:0px">
		<span style="font-size:18px">设置渐变为从右到左。相当于: 270deg</span>
	</dd>
	<dt style="clear:left; float:left">
		<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; to right：</span>
	</dt>
	<dd style="margin:0px; padding:0px">
		<span style="font-size:18px">设置渐变从左到右。相当于: 90deg</span>
	</dd>
	<dt style="clear:left; float:left">
		<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; to top：</span>
	</dt>
	<dd style="margin:0px; padding:0px">
		<span style="font-size:18px">设置渐变从下到上。相当于: 0deg</span>
	</dd>
	<dt style="clear:left; float:left">
		<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; to bottom：</span>
	</dt>
	<dd style="margin:0px; padding:0px">
		<span style="font-size:18px">设置渐变从上到下。相当于: 180deg。<span class="g-color-light">这是默认值，等同于留空不写。</span></span>
	</dd>
</dl>
<h3 class="g-color-light" style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px; line-height:22.1px">
	<span style="font-weight:normal"><span style="font-size:18px">&nbsp; &nbsp;&nbsp;<span style="background-color:rgb(204,204,204)"><span style="font-family:Arial; line-height:22.1px">&lt;color-start|end&gt;</span><span style="font-family:Arial; line-height:22.1px">&nbsp;</span></span>用于指定渐变的起止颜色：</span></span>
</h3>
<dl style="margin:0px; padding:0px; zoom:1; overflow:hidden; line-height:22.1px">
	<dt style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; clear:left; float:left">
		<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;<a target="_blank" href="http://css.doyoe.com/values/color/color.htm" style="text-decoration:none"><span style="font-family:Arial; line-height:22.1px"><span style="color:#000000">&lt;color&gt;</span></span></a>：</span>
	</dt>
	<dd style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px">
		<span style="font-size:18px">指定颜色。</span>
	</dd>
	<dt style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; clear:left; float:left">
		<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;<span style="color:rgb(51,51,51); font-family:Arial; line-height:22.1px">&lt;length&gt;</span><span style="color:#000000">：</span></span>
	</dt>
	<dd style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px">
		<span style="font-size:18px">用长度值指定起止色位置。不允许负值</span>
	</dd>
	<dt style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; clear:left; float:left">
		<span style="font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp;<span style="color:rgb(51,51,51); font-family:Arial; line-height:22.1px">&lt;percentage&gt;</span>：</span>
	</dt>
	<dd style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px">
		<p>
			<span style="font-size:18px">用百分比指定起止色位置。</span>
		</p>
		<p style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px">
			<span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; font-size:18px; line-height:22.1px">&nbsp; &nbsp; 示例：</span>
		</p>
	</dd>
	<dd style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px">
		<p style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px">
			<span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; font-size:18px; line-height:22.1px"><img src="http://img.blog.csdn.net/20160423151637558?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
			</span>
		</p>
	</dd>
	<dd style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; margin:0px; padding:0px">
		<pre code_snippet_id="1658760" snippet_file_name="blog_20160423_1_2620751" name="code" class="css">div {
	width: 200px;
	height: 100px;
	margin: 10px 5px;
	border: 1px solid #ddd000;
}
#LinearStartToEnd {
  float:left;
  background: linear-gradient(#ff0000, #00ff00);
}
#LinearPercentage {
  float:left;
  background: linear-gradient(#0000ff, #ff0000 52%, #00ff00);
}
#LinearAnglePercentage {
  float:left;
  background: linear-gradient(90deg, #ff0000 20%, #00ff00 50%, #000000 80%);
}
#LinearAngle {
  float:left;
  background: linear-gradient(30deg, #ffff00 30%, #ff0000, #00ff00);
}
#LinearTopRight {
  float:left;
  background: linear-gradient(to right top, #00ff00, #ff0000 50%, #0000ff);
}</pre>
		&nbsp; &nbsp; <span style="font-size:18px"><strong>2.</strong><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px"><strong>径向渐变：<span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px">radial-gradient</span></strong></span></span>
	</dd>
	<dd style="margin:0px; padding:0px">
		<p>
			<span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px"><strong><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px">&nbsp; &nbsp; &nbsp;</span></strong></span><span style="font-family:SimSun; font-size:18px; line-height:22.1px">语法：</span>
		</p>
		<p id="position" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
			<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;&lt;position&gt;&nbsp;= [&nbsp;<a target="_blank" href="http://css.doyoe.com/values/length/index.htm" style="text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;length&gt;</span></span></a>① |&nbsp;<a target="_blank" href="http://css.doyoe.com/values/numeric/percentage.htm" style="text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;percentage&gt;</span></span></a>① | left | center① | right ]? [&nbsp;<a target="_blank" href="http://css.doyoe.com/values/length/index.htm" style="text-decoration:none"></a><a target="_blank" href="http://css.doyoe.com/values/length/index.htm" style="line-height:22.1px; text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;length&gt;</span></span></a>② |&nbsp;<a target="_blank" href="http://css.doyoe.com/values/numeric/percentage.htm" style="text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;percentage&gt;</span></span></a>② | top | center② | bottom ]?</span></span>
		</p>
		<p id="shape" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
			<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;&lt;shape&gt;&nbsp;= circle | ellipse</span></span>
		</p>
		<p id="size" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
			<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;&lt;size&gt;&nbsp;= &lt;extent-keyword&gt;|[&lt;circle-size&gt;||&lt;ellipse-size&gt;]</span></span>
		</p>
		<p id="extent-keyword" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
			<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;&lt;extent-keyword&gt;&nbsp;= closest-side | closest-corner | farthest-side | farthest-corner</span></span>
		</p>
		<p id="circle-size" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
			<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;&lt;circle-size&gt;&nbsp;=&nbsp;<a target="_blank" href="http://css.doyoe.com/values/length/length.htm" style="text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;length&gt;</span></span></a></span></span>
		</p>
		<p id="ellipse-size" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
			<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;&lt;ellipse-size&gt;&nbsp;= [&nbsp;<a target="_blank" href="http://css.doyoe.com/values/length/length.htm" style="text-decoration:none"></a><span style="line-height:22.1px">&lt;length&gt;</span>|&nbsp;<a target="_blank" href="http://css.doyoe.com/values/numeric/percentage.htm" style="text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;percentage&gt;</span></span></a>&nbsp;]{2}</span></span>
		</p>
		<p id="dfn-syntax4" style="margin-top:0px; margin-bottom:0px; padding-top:3px; padding-bottom:3px; line-height:22.1px">
			<span style="font-family:Arial"><span style="font-size:18px">&nbsp; &nbsp; &nbsp;&lt;shape-size&gt;&nbsp;=&nbsp;<a target="_blank" href="http://css.doyoe.com/values/length/index.htm" style="text-decoration:none"></a><span style="line-height:22.1px">&lt;length&gt;</span>|&nbsp;<a target="_blank" href="http://css.doyoe.com/values/numeric/percentage.htm" style="line-height:22.1px; text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;percentage&gt;</span></span></a></span></span><span style="color:rgb(51,51,51); text-decoration:none; font-family:Arial; font-size:18px; line-height:22.1px; line-height:22.1px"></span>
		</p>
	</dd>
	<dd style="margin:0px; padding:0px">
		<p>
			<span style="font-size:18px"><span style="font-family:Arial"><span style="line-height:22.1px">&lt;radial-gradient&gt;</span><span style="line-height:22.1px">&nbsp;= radial-gradient([ [ &lt;shape&gt;</span><span style="line-height:22.1px">|| &lt;size&gt;</span><span style="line-height:22.1px">&nbsp;] [ at &lt;position&gt;</span><span style="line-height:22.1px">&nbsp;]? , | at&nbsp;</span><a target="_blank" href="http://css.doyoe.com/values/image/radial-gradient().htm#position" style="line-height:22.1px; text-decoration:none"><span style="line-height:22.1px"><span style="color:#000000">&lt;position&gt;</span></span><span style="line-height:22.1px">&nbsp;</span></a><span style="line-height:22.1px">, ]?<span style="line-height:22.1px">&lt;color-start&gt;</span><span style="line-height:22.1px">[</span></span><span style="line-height:22.1px">[ ,&nbsp;</span><a target="_blank" href="http://css.doyoe.com/values/image/radial-gradient().htm#color-stop" style="line-height:22.1px; text-decoration:none"></a><span style="line-height:22.1px">&lt;color-end&gt;</span><span style="line-height:22.1px">]</span><span style="line-height:22.1px">]+)</span></span><span style="line-height:22.1px"></span></span>
		</p>
	</dd>
</dl>
<p>
	&nbsp; &nbsp; &nbsp; &nbsp;<span style="font-family:Arial; font-size:18px"><span style="background-color:rgb(204,204,204)">&lt;position&gt;</span> 确定圆心的位置。如果提供2个参数，第一个表示横坐标，第二个表示纵坐标；如果只提供一个，第二值默认为50%，即center<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;length&gt;①：用长度值指定径向渐变圆心的横坐标值。可以为负值。</span>
</p>
<p>
	<span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;percentage&gt;①：用百分比指定径向渐变圆心的横坐标值。可以为负值。</span>
</p>
<p>
	<span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;length&gt;②：用长度值指定径向渐变圆心的纵坐标值。可以为负值。</span>
</p>
<p>
	<span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;percentage&gt;②：用百分比指定径向渐变圆心的纵坐标值。可以为负值。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; center①：设置中间为径向渐变圆心的横坐标值。</span>
</p>
<p>
	<span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; center②：设置中间为径向渐变圆心的纵坐标值。</span>
</p>
<p>
	<span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; left：设置左边为径向渐变圆心的横坐标值。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; right：设置右边为径向渐变圆心的横坐标值。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; top：设置顶部为径向渐变圆心的纵坐标值。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; bottom：设置底部为径向渐变圆心的纵坐标值。<br />
	&nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">&lt;shape&gt;</span> 确定圆的类型<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; circle：指定圆形的径向渐变</span>
</p>
<p>
	<span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ellipse：指定椭圆形的径向渐变。<br />
	&nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">&lt;extent-keyword&gt;</span> circle | ellipse 都接受该值作为 size。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; closest-side：指定径向渐变的半径长度为从圆心到离圆心最近的边。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; closest-corner：指定径向渐变的半径长度为从圆心到离圆心最近的角。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; farthest-side：指定径向渐变的半径长度为从圆心到离圆心最远的边。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; farthest-corner：指定径向渐变的半径长度为从圆心到离圆心最远的角。<br />
	&nbsp; &nbsp; &nbsp; &nbsp;<span style="background-color:rgb(204,204,204)">&lt;circle-size&gt; </span>circle 接受该值作为 size。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &lt;length&gt;：用长度值指定正圆径向渐变的半径长度。不允许负值。<br />
	&nbsp; &nbsp; &nbsp; <span style="background-color:rgb(204,204,204)">&nbsp;&lt;ellipse-size&gt;</span> ellipse 接受该值作为 size。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;length&gt;：用长度值指定椭圆径向渐变的横向或纵向半径长度。不允许负值。<br />
	&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&lt;percentage&gt;：用百分比指定椭圆径向渐变的横向或纵向半径长度。不允许负值。</span>
</p>
<dl style="margin:0px; padding:0px; zoom:1; overflow:hidden; font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px">
	<dd style="margin:0px; padding:0px">
		<dl style="margin:0px; padding:0px; zoom:1; overflow:hidden; font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px">
			<dd style="margin:0px; padding:0px">
				<p style="margin:0px; padding:0px">
					<span style="font-family:Arial; font-size:18px">&nbsp; &nbsp; &nbsp;示例：</span>
				</p>
			</dd>
		</dl>
		<p style="font-weight:bold">
			<img src="http://img.blog.csdn.net/20160423150736336?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /><br />
			
		</p>
	</dd>
	<dd style="margin:0px; padding:0px">
		<pre code_snippet_id="1658760" snippet_file_name="blog_20160423_2_2513463" name="code" class="css">#RadialCenterCircle {
  float:left;
	background: radial-gradient(circle at center, #ff0000, #ffff00, #00ffff);
}
#RadialClosestSide {
  float:left;
	background: radial-gradient(circle closest-side, #ff0000, #00ff00, #ffff00);
}
#RadialFarthestSide {
  float:left;
	background: radial-gradient(farthest-side, #ff0000 20%, #ffff00 60%, #00ff00 80%);
}
#RadialRightTop {
  float:left;
	background: radial-gradient(at right top, #ff0000, #ffff00, #00ff00);
}
#RadialRadiusCenter {
  float:left;
	background: radial-gradient(farthest-side at top right, #ff0000, #ffff00, #01fefe);
}
#RadialGroup {
  float:left;
	background:
		radial-gradient(farthest-side at top right, #ff0000, #ffff00, #009f00, transparent),
		radial-gradient(60px at top left, #ff0000, #ffff00, #00ff0e);
}</pre>
		<p>
		</p>
	</dd>
	<dd style="margin:0px; padding:0px">
		<p>
			<strong>&nbsp; &nbsp; &nbsp; &nbsp;</strong><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px"><span style="font-size:18px"><strong>3.</strong></span></span><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px"><span style="font-size:18px"><strong><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px">重复的线性渐变</span>：</strong></span><span style="line-height:22.1px"><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px"><span style="font-size:18px"><strong>repeating-linear-gradient</strong></span></span></span></span>
		</p>
		&nbsp; &nbsp; &nbsp; &nbsp;<span style="font-size:18px">语法和参数类似线性渐变，这里不在赘述。详情请参考CSS手册。</span>
		<p>
		</p>
	</dd>
	<dd style="margin:0px; padding:0px">
		<p>
			<span style="font-size:18px">&nbsp; &nbsp; &nbsp;示例：</span>
		</p>
	</dd>
	<dd style="margin:0px; padding:0px">
		<p>
			<span style="font-size:18px">&nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160423151009714?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" /></span>
		</p>
	</dd>
	<dd style="margin:0px; padding:0px">
		<pre code_snippet_id="1658760" snippet_file_name="blog_20160423_3_2685225" name="code" class="css">#RepeatingLinearPercentage{
  float:left;
	background: repeating-linear-gradient(#ff0000, #00ff00 10%, #000000 15%);
}
#RepeatingLinearRight {
  float:left;
	background: repeating-linear-gradient(to right, #ff0000, #00ff00 10%, #000000 15%);
}
#RepeatingLinearAngle {
  float:left;
	background: repeating-linear-gradient(45deg, #ff0000, #00ff00 10%, #0000ff 15%);
}
#RepeatingLinearBottomLeft {
  float:left;
	background: repeating-linear-gradient(to bottom left, #00ffff, #ff0000 10%, #00ff00 15%);
}
</pre>
		&nbsp; &nbsp; &nbsp;&nbsp;<span style="font-size:13.3333px; line-height:22.1px"><span style="font-size:18px"><strong>3.</strong></span></span><span style="line-height:22.1px"><span style="font-size:18px"><strong><span style="line-height:22.1px">重复的径向渐变</span>：</strong></span><span style="line-height:22.1px"><span style="line-height:22.1px"><strong><span style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; line-height:22.1px"><span style="font-size:18px">repeating-radial-gradient</span></span></strong></span></span></span>
		<p>
		</p>
	</dd>
	<dd style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; font-size:13.3333px; line-height:22.1px; margin:0px; padding:0px">
		<p>
			&nbsp; &nbsp; &nbsp; &nbsp;<span style="font-size:18px">语法和参数类似径向渐变，这里不在赘述。详情请参考CSS手册。</span>
		</p>
	</dd>
	<dd style="font-family:verdana,宋体,arial,georgia,helvetica,sans-serif; font-size:13.3333px; line-height:22.1px; margin:0px; padding:0px">
		<p>
			<span style="font-size:18px">&nbsp; &nbsp; &nbsp;示例：</span>
		</p>
		&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<img src="http://img.blog.csdn.net/20160423150023551?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" />
	</dd>
	<dd style="margin:0px; padding:0px">
		<pre code_snippet_id="1658760" snippet_file_name="blog_20160423_4_8083418" name="code" class="css">#RepeatingRadialCircle {
  float:left;
	background: repeating-radial-gradient(circle, #ff0000 0, #00ff00 10%, #0000ff 15%);
}
#RepeatingRadialTopLeft {
  float:left;
	background: repeating-radial-gradient(at top left, #ff0000, #00ff00 10%, #0de0f0 15%, #ffff00 20%, #000000 25%);
}
#RepeatingRadialClosestCorner {
  float:left;
	background: repeating-radial-gradient(circle closest-corner at 20px 50px, #00ff00, #ff0000 10%, #00ffff 20%, #ffff00 30%, #ff00ff 40%);
}</pre>
		&nbsp; &nbsp; &nbsp;&nbsp;<span style="font-size:18px">完整的例子：</span>
		<p>
			<img src="http://img.blog.csdn.net/20160423150140859?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQv/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast" alt="" style="font-size:18px; line-height:22.1px" />
		</p>
	</dd>
	<dd style="margin:0px; padding:0px">
		<pre code_snippet_id="1658760" snippet_file_name="blog_20160423_5_1845410" name="code" class="html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
&lt;meta charset=&quot;utf-8&quot; /&gt;
&lt;title&gt;ImageCSS3&lt;/title&gt;
&lt;style&gt;
div {
	width: 200px;
	height: 100px;
	margin: 10px 5px;
	border: 1px solid #ddd000;
}
#LinearStartToEnd {
  float:left;
  background: linear-gradient(#ff0000, #00ff00);
}
#LinearPercentage {
  float:left;
  background: linear-gradient(#0000ff, #ff0000 52%, #00ff00);
}
#LinearAnglePercentage {
  float:left;
  background: linear-gradient(90deg, #ff0000 20%, #00ff00 50%, #000000 80%);
}
#LinearAngle {
  float:left;
  background: linear-gradient(30deg, #ffff00 30%, #ff0000, #00ff00);
}
#LinearTopRight {
  float:left;
  background: linear-gradient(to right top, #00ff00, #ff0000 50%, #0000ff);
}

#RadialCenterCircle {
  float:left;
	background: radial-gradient(circle at center, #ff0000, #ffff00, #00ffff);
}
#RadialClosestSide {
  float:left;
	background: radial-gradient(circle closest-side, #ff0000, #00ff00, #ffff00);
}
#RadialFarthestSide {
  float:left;
	background: radial-gradient(farthest-side, #ff0000 20%, #ffff00 60%, #00ff00 80%);
}
#RadialRightTop {
  float:left;
	background: radial-gradient(at right top, #ff0000, #ffff00, #00ff00);
}
#RadialRadiusCenter {
  float:left;
	background: radial-gradient(farthest-side at top right, #ff0000, #ffff00, #01fefe);
}
#RadialGroup {
  float:left;
	background:
				radial-gradient(farthest-side at top right, #ff0000, #ffff00, #009f00, transparent),
				radial-gradient(60px at top left, #ff0000, #ffff00, #00ff0e);
}

#RepeatingLinearPercentage{
  float:left;
	background: repeating-linear-gradient(#ff0000, #00ff00 10%, #000000 15%);
}
#RepeatingLinearRight {
  float:left;
	background: repeating-linear-gradient(to right, #ff0000, #00ff00 10%, #000000 15%);
}
#RepeatingLinearAngle {
  float:left;
	background: repeating-linear-gradient(45deg, #ff0000, #00ff00 10%, #0000ff 15%);
}
#RepeatingLinearBottomLeft {
  float:left;
	background: repeating-linear-gradient(to bottom left, #00ffff, #ff0000 10%, #00ff00 15%);
}

#RepeatingRadialCircle {
  float:left;
	background: repeating-radial-gradient(circle, #ff0000 0, #00ff00 10%, #0000ff 15%);
}
#RepeatingRadialTopLeft {
  float:left;
	background: repeating-radial-gradient(at top left, #ff0000, #00ff00 10%, #0de0f0 15%, #ffff00 20%, #000000 25%);
}
#RepeatingRadialClosestCorner {
  float:left;
	background: repeating-radial-gradient(circle closest-corner at 20px 50px, #00ff00, #ff0000 10%, #00ffff 20%, #ffff00 30%, #ff00ff 40%);
}

&lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;!-- 指定线性渐变起止色 --&gt;
&lt;div id=&quot;LinearStartToEnd&quot;&gt;&lt;/div&gt;
&lt;!-- 指定线性渐变起止色位置 --&gt;
&lt;div id=&quot;LinearPercentage&quot;&gt;&lt;/div&gt;
&lt;!-- 指定线性渐变颜色渐变方向和起止色位置 --&gt;
&lt;div id=&quot;LinearAnglePercentage&quot;&gt;&lt;/div&gt;
&lt;!-- 指定线性渐变颜色渐变方向 --&gt;
&lt;div id=&quot;LinearAngle&quot;&gt;&lt;/div&gt;
&lt;!-- 设置渐变从右上到左下 --&gt;
&lt;div id=&quot;LinearTopRight&quot;&gt;&lt;/div&gt;

&lt;!-- 浮动Div换行，此处指定Div宽高和边界，是为了覆盖前面定义的Div统一CSS样式，
 可以尝试去掉指定的Div宽高和边界，看看效果 --&gt;
&lt;div style=&quot;width:0; height:0; border:none; clear:both&quot;&gt;&lt;/div&gt;
&lt;!-- 以中心点为圆心的圆形径向渐变 --&gt;
&lt;div id=&quot;RadialCenterCircle&quot;&gt;&lt;/div&gt;
&lt;!-- 径向渐变半径长度：圆心到离圆心最近边的长度 --&gt;
&lt;div id=&quot;RadialClosestSide&quot;&gt;&lt;/div&gt;
&lt;!-- 径向渐变半径长度：圆心到离圆心最远边的长度 --&gt;
&lt;div id=&quot;RadialFarthestSide&quot;&gt;&lt;/div&gt;
&lt;!-- 左边为径向渐变圆心的横坐标值,顶边为径向渐变圆心的纵坐标值 --&gt;
&lt;div id=&quot;RadialRightTop&quot;&gt;&lt;/div&gt;
&lt;!-- 同时指定径向渐变的圆心和半径 --&gt;
&lt;div id=&quot;RadialRadiusCenter&quot;&gt;&lt;/div&gt;
&lt;!-- 径向渐变组合 --&gt;
&lt;div id=&quot;RadialGroup&quot;&gt;&lt;/div&gt;

&lt;div style=&quot;width:0; height:0; border:none; clear:both&quot;&gt;&lt;/div&gt;
&lt;!-- 指定颜色起止色位置的重复线性渐变 --&gt;
&lt;div id=&quot;RepeatingLinearPercentage&quot;&gt;&lt;/div&gt;
&lt;!-- 从左到右渐变的重复线性渐变 --&gt;
&lt;div id=&quot;RepeatingLinearRight&quot;&gt;&lt;/div&gt;
&lt;!-- 渐变角度为45度的重复线性渐变 --&gt;
&lt;div id=&quot;RepeatingLinearAngle&quot;&gt;&lt;/div&gt;
&lt;!-- 从左下到右上的重复线性渐变 --&gt;
&lt;div id=&quot;RepeatingLinearBottomLeft&quot;&gt;&lt;/div&gt;

&lt;div style=&quot;width:0; height:0; border:none; clear:both&quot;&gt;&lt;/div&gt;
&lt;!-- 圆形重复径向渐变 --&gt;
&lt;div id=&quot;RepeatingRadialCircle&quot;&gt;&lt;/div&gt;
&lt;!-- 渐变方向为左上到右下的重复径向渐变 --&gt;
&lt;div id=&quot;RepeatingRadialTopLeft&quot;&gt;&lt;/div&gt;
&lt;!-- 重复径向渐变：渐变半径长度为从圆心到离圆心最近的角的距离 --&gt;
&lt;div id=&quot;RepeatingRadialClosestCorner&quot;&gt;&lt;/div&gt;

&lt;/body&gt;
&lt;/html&gt;
</pre>
		&nbsp; &nbsp; &nbsp;<span style="font-size:18px">参考：CSS参考手册：<a target="_blank" href="http://css.doyoe.com/">http://css.doyoe.com/</a></span><br />
		
		<p>
		</p>
	</dd>
</dl>