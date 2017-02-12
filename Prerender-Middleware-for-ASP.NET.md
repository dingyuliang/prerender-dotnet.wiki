This is an application level middleware solution for prerender.

### Requirements
* .NET Framework 4.6.2
* Microsoft.Web.Infrastructure (>= 1.0.0)

### User Guide
* Download from Nuget: 
```
Install-Package DotNetOpen.PrerenderModule  
```
* Configure PrerenderHttpModule in your ASP.NET or ASP.NET MVC project, there are two ways to configure:   
      * Option 1: Use UsePrestartForPrenderModule app setting. Once UsePrestartForPrenderModule is true, it means we will use PreApplicationStartMethodAttribute to dynamically load the http module.
      * Option 2: Use Web.config to configure PrerenderHttpModule (set UsePrestartForPrenderModule = false), please make sure you use Integrated Mode for application pool.

### Sample code
You can download the sample project from: 

https://github.com/dingyuliang/prerender-dotnet/tree/master/src/DotNetPrerender/DotNetOpen.PrerenderModule.Mvc