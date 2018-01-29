<h3>1.到极光官网注册账号，新建应用获得appkey。</h3>
<p>详见：<a href="https://www.jiguang.cn/app/list">极光官网</a></p>
<p>相信在这一步应该没什么问题，注册帐号需要公司名称，应该可以随便写，当然也可以填你公司名称。随后创建应用就可以得到key</p>
<p><img src="https://i.imgur.com/k4Z9MS1.png" /></p>
<h3>2.找文档哟，找文档</h3>
<p><a href="https://docs.jiguang.cn/jpush/client/client_plugins/">关于极光插件使用文档地址</a></p>
<p>一直觉得既然官方有文档，就按照文档来，如果有坑我就记录下来~顺便安利一下，谷歌的开发文档是写得最好的，如果你们有机会体验的话~</p>
<h3>2.1接着我们是应该关于PhoneGap 的插件</h3>
<p><a href="https://github.com/jpush/jpush-phonegap-plugin">PhoneGap 的插件文档地址：</a></p>
<h3>3 通过 Cordova Plugins 安装</h3>
<ul>
<li>通过 Cordova Plugins 安装，要求 Cordova CLI 5.0+：</li>
</ul>
<pre>
    cordova plugin add jpush-phonegap-plugin --variable APP_KEY=your_jpush_appkey
</pre>
<ul>
<li>或直接通过 url 安装：</li>
</ul>
<pre>
    cordova plugin add https://github.com/jpush/jpush-phonegap-plugin.git --variable APP_KEY=your_jpush_appkey
</pre>
<ul>
<li>或下载到本地安装：</li>
</ul>
<pre>
    cordova plugin add Your_Plugin_Path --variable APP_KEY=your_jpush_appkey

</pre>
<p>APP<em>KEY(your</em>jpush_appkey)也就是我上图中打马克的位置,因为网络问题，家里的垃圾网络三个都失效了</p>
<p>回到公司重新试了下</p>
<p>接着遇到报错...无数个错，最后把node_modules删除调后用，不用cnpm下载，用npm下载</p>
<p>成功！报错的可以仔细看看错误，大多数是跟node_modules报错有关，试试我这种办法</p>
<h3>4.开始写代码</h3>
<p>配置十小时，代码一分钟....真心费功夫，说不定下次换台电脑又用不了</p>
<h4>html代码</h4>
<pre><code>&lt;button ion-button block (click)=&quot;initJPush()&quot;&gt;启动推送&lt;/button&gt;
&lt;ion-item&gt;
  &lt;ion-label floating&gt;别名 Alias&lt;/ion-label&gt;
  &lt;ion-input type=&quot;text&quot; [(ngModel)]=&quot;alias&quot;&gt;&lt;/ion-input&gt;
&lt;/ion-item&gt;
&lt;button ion-button block (click)=&quot;setAlias()&quot; [disabled]=&quot;alias == ''&quot;&gt;设置别名&lt;/button&gt;

&lt;ion-list&gt;
  &lt;ion-item text-wrap *ngFor=&quot;let msg of msgList&quot;&gt;
    &lt;ion-avatar item-left&gt;
      &lt;img src=&quot;assets/user.jpg&quot;&gt;
    &lt;/ion-avatar&gt;
    &lt;h2&gt;通知&lt;/h2&gt;
    &lt;p&gt;{{msg.content}}&lt;/p&gt;
  &lt;/ion-item&gt;
&lt;/ion-list&gt;
</code></pre>

<h4>ts代码</h4>
<p>declare var window; //这一句话非常重要记得加上</p>
<pre>


import { Component } from '@angular/core';
 
import { NavController } from 'ionic-angular';
declare var window;
@Component({
selector: 'page-home',
templateUrl: 'home.html'
})
export class HomePage {
alias: string = '';
msgList:Array<any>=[];
constructor(public navCtrl: NavController) {
 
}
initJPush() {
//启动极光推送
if (window.plugins && 　window.plugins.jPushPlugin) {
window.plugins.jPushPlugin.init();
document.addEventListener("jpush.receiveNotification", () => {
this.msgList.push({content:window.plugins.jPushPlugin.receiveNotification.alert})
}, false);
}
}
setAlias() {
//设置Alias
if (this.alias && this.alias.trim() != '') {
window.plugins.jPushPlugin.setAlias(this.alias);
}else alert('Alias不能为空')
}
}
</pre>
<p>5.运行</p>
<pre><code>ionic cordova run android
</code></pre>

<p>这里需要下载gradle3.3,如果网络没问题，一般没什么问题，启动apk后，记得点击一下启动推送,然后在极光推送发一下推送就行了</p>
<p><img src="https://i.imgur.com/rYSzh9n.png" /></p>
<p>6.关于推送的一些事</p>
<p>在ios和android中，推送是很难达到及时推送率，而对于安卓不同的厂商定制系统中，推送不一定能收到也是很正常的</p>
<p>如果有很多关于推送的问题 建议去官方github去提issue</p>
<p><a href="https://github.com/jpush/jpush-phonegap-plugin">ionic极光插件github地址</a></p>
<p>参考：<a href="https://www.cnblogs.com/hedengyao/p/6423115.html">Ionic2中使用第三方插件极光推送</a></p>
