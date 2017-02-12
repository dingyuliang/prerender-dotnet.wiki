This is an application level middleware solution for prerender. This can be used for both ASP.NET WebForm and MVC.

### Requirements
* .NET Framework 4.6.2
* Microsoft.Web.Infrastructure (>= 1.0.0)

### User Guide
#### Download from Nuget: 
```
**Install-Package DotNetOpen.PrerenderModule  **
```
#### Configure PrerenderHttpModule in your ASP.NET or ASP.NET MVC project, there are two ways to configure: 
  
  * Option 1: Use UsePrestartForPrenderModule app setting. Once UsePrestartForPrenderModule is true, it means we will use PreApplicationStartMethodAttribute to dynamically load the http module.

        ```
        <add key="UsePrestartForPrenderModule" value="true" />
        ```

  * Option 2: Use Web.config to configure PrerenderHttpModule (set UsePrestartForPrenderModule = false), please make sure you use Integrated Mode for application pool.

        ```
        <add key="UsePrestartForPrenderModule" value="false" />
        ```

#### Configure web.config for prerender options.
  * Add Configuration Section
```
<section name="prerender" type="DotNetOpen.PrerenderModule.Configuration.PrerenderConfigurationSection, DotNetOpen.PrerenderModule" />
```
  * Add Configuration Element
```
<!--prerender settings-->
<!--CrawlerUserAgentPattern: "(baiduspider)|(facebookexternalhit)|(twitterbot)|(rogerbot)|(linkedinbot)|(embedly)|(quora link preview)|(showyoubot)|(outbrain)|(pinterest)|(google\\.com)|(slackbot)|(vkShare)|(W3C_Validator)|(redditbot)|(Applebot)|(WhatsApp)|(flipboard)|(tumblr)|(bitlybot)|(SkypeUriPreview)|(nuzzel)|(Discordbot)|(Google Page Speed)|(x\\-bufferbot)"-->
<!--WhiteListPattern, BlackListPattern: will check raw URL, which includes query string-->
<!--AdditionalExtensionPattern: will only check extension-->
<prerender ServiceUrl="http://localhost:3000" Token="" WhiteListPattern="" BlackListPattern="" AdditionalExtensionPattern="" ProxyUrl="" ProxyPort="80"></prerender>
``` 
  If you want to add your own CrawlerUserAgentPattern which is different from default, you can add an attribute on prerender element; Otherwise, don't add CrawlerUserAgentPattern attribute.
#### Web.config Setting Options:
  * ServiceUrl: The prerender service URL, either prerender.io company service, http://service.prerender.io; Or the service you build by your own
  * Token: If the prerender service has token, please set this option, otherwise, leave it EMPTY.
  * WhiteListPattern: Specify the URL regex pattern which always need  
  * BlackListPattern:
  * AdditionalExtensionPattern:
  * ProxyUrl:
  * ProxyPort:
  * CrawlerUserAgentPattern:
  Check Priority from top to bottom, highest to lowest.
  * _escaped_fragment_: 

    PrerenderHttpModule supports _escaped_fragment_ query string, if you have _escaped_fragment_ in your query string, it will use Prerender service.
  * CrawlerUserAgentPattern: 

    If there is no _escaped_fragment_, then it will check CrawlerUserAgentPattern. If you don't have CrawlerUserAgentPattern option in web.config, we will use default value: (google)|(bing)|(Slurp)|(DuckDuckBot)|(YandexBot)|(baiduspider)|(Sogou)|(Exabot)|(ia_archiver)|(facebot)|(facebook)|(twitterbot)|(rogerbot)|(linkedinbot)|(embedly)|(quora)|(pinterest)|(slackbot)|(redditbot)|(Applebot)|(WhatsApp)|(flipboard)|(tumblr)|(bitlybot)|(Discordbot)
    If the request user agent matches this regex pattern, it will use Prerender service.
  * Default file extension ignore.

    There is a default file extension regex pattern: _\\.vxml|js|css|less|png|jpg|jpeg|gif|pdf|doc|txt|zip|mp3|rar|exe|wmv|doc|avi|ppt|mpg|mpeg|tif|wav|mov|psd|ai|xls|mp4|m4a|swf|dat|dmg|iso|flv|m4v|torrent_, if the relative URL matches this, it won't use prerender service.
  * AdditionalExtensionPattern

### Sample code
You can download the sample project from: 

https://github.com/dingyuliang/prerender-dotnet/tree/master/src/DotNetPrerender/DotNetOpen.PrerenderModule.Mvc

Test Page: ~/Home/About